# FIFO Inventory Costing That Stays Correct After Returns

*Written from `billing/services.py` in AlphaPK (Django REST Framework, PostgreSQL).*

A wholesaler buys the same product in batches at different prices, then sells it. Profit depends on which batch a sale is charged against. FIFO says: the oldest stock is consumed first.

## The data model in one picture

```
PurchaseBatch A  (20 units @ 60)   remaining: 20
PurchaseBatch B  (10 units @ 70)   remaining: 10
        |
   Invoice line: sell 25 units
        |
FIFOLedger rows:  A x 20 @ 60,  B x 5 @ 70
Blended COGS per unit = (20*60 + 5*70) / 25 = 62.00
```

## Consuming stock

`_run_fifo` walks the batches oldest first, takes `min(batch.remaining, still_needed)` from each, writes one `FIFOLedger` row per batch consumed, and decrements `remaining_quantity`. It returns the blended cost per unit, which is stored on the invoice line when the invoice is confirmed, so later price changes can't rewrite history.

Two details matter:

- **Tax-inclusive cost.** The unit cost is `batch.total_price / batch.quantity`, not the list price. That is what was actually paid after GST and withholding tax.
- **Row locks.** Batches are loaded with `select_for_update()` inside the confirmation transaction. Two simultaneous confirmations can't consume the same units, and locks are acquired in FIFO order so they can't deadlock each other.

## Returns: reverse, never delete

A return restores units to the batches they came from. `_reverse_fifo` goes newest-layer-first and appends a **negative** ledger row that points back to the layer it reverses (`reverses=layer`). Nothing is deleted, so the audit trail stays complete.

The subtle bug it avoids: a customer returns 3 units, then later 2 more from the same invoice line. The second return must not re-credit units already restored by the first. So each layer's available amount is its original quantity plus the sum of its existing (negative) reversals:

```python
already_reversed = layer.reversal_entries.aggregate(total=Sum("quantity"))["total"] or 0
available = layer.quantity + already_reversed
```

Without that netting, one batch is over-credited, an older one is under-credited, and inventory value silently drifts.

## What the tests caught

CI once failed on two stale tests. A purchase return changes the product's average unit cost, for example `(60x20 - 50x4) / 16 = 62.5`, and the tests still expected 60. The code was right and the tests were out of date. After updating them, the suite (500+ tests) runs green on PostgreSQL in GitHub Actions on every push.

**Takeaway:** for money-shaped logic, make every change an append-only entry, lock what you mutate, and test the sequences (sale, return, second return) rather than single operations.
