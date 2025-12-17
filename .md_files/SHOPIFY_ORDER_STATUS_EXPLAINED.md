# 📦 Shopify Order Status - When Orders Are Sent to JTL FFN

## 🎯 Quick Answer

**Orders are sent to JTL FFN when:**
- ✅ **Order is PAID** (trigger: `orders/paid`)
- ✅ **Order is NOT fully fulfilled** (filter: `fulfillment_status !== "fulfilled"`)

This includes:
- ✅ **Paid + Unfulfilled** → Sent ✅
- ✅ **Paid + Partial (In Progress)** → Sent ✅
- ❌ **Paid + Fulfilled** → Blocked ❌

---

## 📊 Shopify Fulfillment Status Values

| Status | Meaning | Sent to JTL FFN? | Why? |
|--------|---------|------------------|------|
| `null` | Newly paid, not yet processed | ✅ **YES** | Not fulfilled yet |
| `"unfulfilled"` | Explicitly marked as unfulfilled | ✅ **YES** | Needs to be shipped |
| `"partial"` | Some items fulfilled, some not (in progress) | ✅ **YES** | Still has items to ship |
| `"fulfilled"` | All items have been shipped | ❌ **NO** | Already done! |

---

## 🔄 Complete Flow Example

### Scenario: Customer orders 3 items, pays by bank transfer

**Day 0 (Order Created):**
```
Order Status: "pending payment"
Financial Status: "pending"
Fulfillment Status: null
→ orders/paid does NOT fire ❌
→ Nothing sent to JTL FFN ✅ Correct!
```

**Day 4 (Payment Confirmed):**
```
Order Status: "paid"
Financial Status: "paid"
Fulfillment Status: "unfulfilled" (or null)
→ orders/paid fires ✅
→ Filter: "unfulfilled" !== "fulfilled"? YES ✅
→ Sent to JTL FFN ✅ Perfect!
```

**Day 5 (JTL FFN Ships 2 Items):**
```
Order Status: "paid"
Financial Status: "paid"
Fulfillment Status: "partial" (2 items shipped, 1 remaining)
→ If orders/paid fires again (rare):
→ Filter: "partial" !== "fulfilled"? YES ✅
→ Would be sent again (but JTL FFN will handle duplicates)
```

**Day 6 (All Items Shipped):**
```
Order Status: "paid"
Financial Status: "paid"
Fulfillment Status: "fulfilled" (all items shipped)
→ If orders/paid fires again (rare):
→ Filter: "fulfilled" !== "fulfilled"? NO ❌
→ Blocked! ✅ Correct! (already shipped)
```

---

## 🤔 Your Question: "Unfulfilled" vs "In Progress"

### **"Unfulfilled"** (`fulfillment_status = "unfulfilled"`)
- Order is paid
- **No items have been shipped yet**
- Ready to be sent to warehouse
- ✅ **Sent to JTL FFN**

### **"In Progress"** (`fulfillment_status = "partial"`)
- Order is paid
- **Some items have been shipped, some haven't**
- Still needs fulfillment for remaining items
- ✅ **Also sent to JTL FFN** (because filter allows it)

### **"Fulfilled"** (`fulfillment_status = "fulfilled"`)
- Order is paid
- **All items have been shipped**
- Nothing left to do
- ❌ **Blocked by filter** (won't be sent)

---

## ⚙️ Current Workflow Logic

```javascript
// Trigger: orders/paid
// Fires when: Order financial_status changes to "paid"

// Filter: fulfillment_status !== "fulfilled"
IF (fulfillment_status !== "fulfilled") {
  // TRUE → Send to JTL FFN ✅
  // This includes:
  //   - null (newly paid)
  //   - "unfulfilled" (not started)
  //   - "partial" (in progress)
} ELSE {
  // FALSE → Skip ❌
  // Only "fulfilled" orders reach here
}
```

---

## 💡 Why This Logic Works

### ✅ **Advantages:**
1. **Catches all paid orders that need shipping** (unfulfilled + partial)
2. **Prevents duplicates** (blocks already fulfilled orders)
3. **Handles partial fulfillments** (if some items ship separately)
4. **Simple and reliable** (one clear condition)

### ⚠️ **Edge Case:**
If an order is **partially fulfilled** (some items shipped, some not), the workflow might send it again. However:
- JTL FFN API will handle this (likely returns "already exists" or updates the order)
- The order mapping node tracks what's been sent
- This is rare (usually orders are fulfilled all at once)

---

## 🔧 If You Want to Be More Strict

If you want to **ONLY** send orders that are completely unfulfilled (not partial), you could change the filter to:

```javascript
// More strict: Only send if completely unfulfilled
IF (fulfillment_status === null OR fulfillment_status === "unfulfilled") {
  // Send to JTL FFN
} ELSE {
  // Skip (includes "partial" and "fulfilled")
}
```

**But the current logic is better because:**
- If an order is partially fulfilled, the remaining items still need to be shipped
- JTL FFN can handle partial orders
- It's safer to send it than to miss it

---

## ✅ Summary

**Your workflow sends orders when:**
- ✅ Order is **PAID** (trigger requirement)
- ✅ Order is **NOT fully fulfilled** (filter requirement)
  - Includes: `null`, `"unfulfilled"`, `"partial"`
  - Excludes: `"fulfilled"`

**So to answer your question:**
- **"Paid + Unfulfilled"** → ✅ Sent
- **"Paid + In Progress (Partial)"** → ✅ Also sent
- **"Paid + Fulfilled"** → ❌ Not sent

**This is the correct behavior!** 🎯

