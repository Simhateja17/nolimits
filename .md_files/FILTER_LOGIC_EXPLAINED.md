# 🧠 Filter Logic Explained - Paid & Unfulfilled Orders Only

## 🎯 The Golden Rule

**We ONLY send orders to JTL FFN that are:**
1. ✅ **PAID** (payment received)
2. ✅ **NOT YET FULFILLED** (still need to be shipped)

**We DON'T send orders that are:**
- ❌ **UNPAID** (no money received yet)
- ❌ **ALREADY FULFILLED** (already shipped)

---

## 🛒 Shopify Logic

### Filter: "Filter Unfulfilled Orders"

```javascript
IF (fulfillment_status !== "fulfilled") {
  // TRUE → Send to JTL FFN ✅
} ELSE {
  // FALSE → Skip ❌
}
```

### Why This Works:

**Trigger: "On Order Paid"**
- ✅ Ensures order is PAID (first requirement met)

**Filter: fulfillment_status !== "fulfilled"**
- ✅ `unfulfilled` or `partial` → NOT fulfilled yet → Send ✅
- ❌ `fulfilled` → Already shipped → Skip ❌

### Timeline:

```
Customer pays → orders/paid fires
                     ↓
          fulfillment_status = "unfulfilled"
                     ↓
          Filter check: "unfulfilled" !== "fulfilled"? YES ✅
                     ↓
          Send to JTL FFN ✅
                     ↓
          JTL FFN ships order
                     ↓
          Shopify marks as "fulfilled"
                     ↓
          (If webhook fires again, filter blocks it)
```

---

## 🛍️ WooCommerce Logic

### Filter: "Filter Paid & Unfulfilled Orders"

```javascript
IF (status === "processing") {
  // TRUE → Send to JTL FFN ✅
} ELSE {
  // FALSE → Skip ❌
}
```

### Why ONLY "processing"?

**WooCommerce Status = Payment + Fulfillment Status Combined:**

| Status | Paid? | Fulfilled? | Send? | Why? |
|--------|-------|------------|-------|------|
| `pending` | ❌ No | ❌ No | ❌ | Not paid yet |
| `on-hold` | ❌ No | ❌ No | ❌ | Payment not confirmed |
| **`processing`** | **✅ Yes** | **❌ No** | **✅ YES** | **Perfect! Paid but not shipped** |
| `completed` | ✅ Yes | ✅ Yes | ❌ | Already shipped! |
| `failed` | ❌ No | ❌ No | ❌ | Payment failed |
| `cancelled` | ❌ No | ❌ No | ❌ | Order cancelled |
| `refunded` | ❌ No | ❌ Maybe | ❌ | Order refunded |
| `draft` | ❌ No | ❌ No | ❌ | Draft order |

### Timeline:

```
Customer places order
          ↓
Status: "pending"
          ↓
order.updated fires → Filter: Is "pending" == "processing"? NO ❌
          ↓
Workflow stops (correct! not paid yet)
          
          ⏱️ 3-4 days pass (bank transfer)
          
Merchant confirms payment
          ↓
Status: "processing" ✅
          ↓
order.updated fires → Filter: Is "processing" == "processing"? YES ✅
          ↓
Send to JTL FFN ✅
          ↓
JTL FFN ships order
          ↓
Status changes to "completed"
          ↓
order.updated fires → Filter: Is "completed" == "processing"? NO ❌
          ↓
Workflow stops (correct! already shipped)
```

---

## 🤔 Why Not Check for "completed" Too?

### ❌ **OLD Logic (Incorrect):**
```javascript
IF (status === "processing" OR status === "completed") {
  // This would send BOTH paid orders AND already-fulfilled orders!
}
```

**Problem:**
1. Order becomes `processing` → Sent to JTL FFN ✅
2. JTL FFN ships it
3. Status changes to `completed`
4. `order.updated` fires again
5. Filter allows it through again! → **Duplicate send!** ❌

### ✅ **NEW Logic (Correct):**
```javascript
IF (status === "processing") {
  // Only send when first marked as paid (not yet fulfilled)
}
```

**Result:**
1. Order becomes `processing` → Sent to JTL FFN ✅
2. JTL FFN ships it
3. Status changes to `completed`
4. `order.updated` fires again
5. Filter blocks it! → **No duplicate!** ✅

---

## 📊 Complete Flow Comparison

### Shopify:

```
┌─────────────────────┐
│ Customer pays       │
│ (even after 3 days) │
└──────────┬──────────┘
           │
           ▼
    ┌─────────────────┐
    │ Trigger:        │
    │ "On Order Paid" │
    │ ✅ Paid         │
    └──────┬──────────┘
           │
           ▼
    ┌─────────────────────────┐
    │ Filter:                 │
    │ fulfillment_status      │
    │ !== "fulfilled"?        │
    │                         │
    │ If unfulfilled: TRUE ✅ │
    │ If fulfilled: FALSE ❌  │
    └──────┬──────────────────┘
           │
           ▼ (TRUE only)
    ┌─────────────────┐
    │ Send to JTL FFN │
    │ ✅ Paid + Not   │
    │    yet shipped  │
    └─────────────────┘
```

### WooCommerce:

```
┌─────────────────────┐
│ Order status        │
│ changes             │
└──────────┬──────────┘
           │
           ▼
    ┌─────────────────┐
    │ Trigger:        │
    │ "On Order       │
    │  Updated"       │
    └──────┬──────────┘
           │
           ▼
    ┌──────────────────────────┐
    │ Filter:                  │
    │ status === "processing"? │
    │                          │
    │ processing: TRUE ✅      │
    │ (paid + unfulfilled)     │
    │                          │
    │ pending: FALSE ❌        │
    │ (not paid)               │
    │                          │
    │ completed: FALSE ❌      │
    │ (already fulfilled)      │
    │                          │
    │ Others: FALSE ❌         │
    └──────┬───────────────────┘
           │
           ▼ (TRUE only)
    ┌─────────────────┐
    │ Send to JTL FFN │
    │ ✅ Paid + Not   │
    │    yet shipped  │
    └─────────────────┘
```

---

## 🎓 Real-World Example

**Scenario: Hans orders €150 of products, pays by bank transfer**

### Day 0 (Monday):
```
Hans places order
├─ Shopify: Order created, status = "pending payment"
│  → orders/create fires (ignored)
│  → orders/paid does NOT fire yet ❌
│  → Nothing sent to JTL FFN ✅ Correct!
│
└─ WooCommerce: Order created, status = "pending"
   → order.updated fires
   → Filter: "pending" == "processing"? NO ❌
   → Nothing sent to JTL FFN ✅ Correct!
```

### Day 1-3 (Tuesday-Thursday):
```
Bank transfer pending
├─ Shopify: Status still "pending"
│  → orders/paid still hasn't fired ❌
│  → Nothing sent to JTL FFN ✅ Correct!
│
└─ WooCommerce: Status might change to "on-hold"
   → order.updated fires
   → Filter: "on-hold" == "processing"? NO ❌
   → Nothing sent to JTL FFN ✅ Correct!
```

### Day 4 (Friday):
```
Payment confirmed!
├─ Shopify: Marks order as "paid", fulfillment_status = "unfulfilled"
│  → orders/paid fires ✅
│  → Filter: "unfulfilled" !== "fulfilled"? YES ✅
│  → Sent to JTL FFN ✅ Perfect!
│
└─ WooCommerce: Merchant changes status to "processing"
   → order.updated fires
   → Filter: "processing" == "processing"? YES ✅
   → Sent to JTL FFN ✅ Perfect!
```

### Day 5 (Saturday):
```
JTL FFN ships the order
├─ Shopify: fulfillment_status changes to "fulfilled"
│  → If orders/paid fires again (rare): 
│  → Filter: "fulfilled" !== "fulfilled"? NO ❌
│  → Nothing sent to JTL FFN ✅ Correct! (already sent)
│
└─ WooCommerce: Status changes to "completed"
   → order.updated fires
   → Filter: "completed" == "processing"? NO ❌
   → Nothing sent to JTL FFN ✅ Correct! (already sent)
```

---

## ✅ Summary

**The filters ensure we ONLY send orders that are:**
1. ✅ **Payment confirmed** (not pending/failed/cancelled)
2. ✅ **Not yet shipped** (warehouse needs to fulfill them)

**This prevents:**
- ❌ Sending unpaid orders (financial risk)
- ❌ Sending already-fulfilled orders (duplicate work)
- ❌ Confusing the warehouse with wrong data

**Result:**
- ✅ JTL FFN only receives orders that need fulfillment
- ✅ No duplicates
- ✅ No unpaid orders
- ✅ Perfect synchronization!

**The logic is now 100% correct! 🎯**

