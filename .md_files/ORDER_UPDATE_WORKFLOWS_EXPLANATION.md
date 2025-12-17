# 📦 Order Update Workflows - Why & How

## ❓ Why Do We Need These Workflows?

### **The Problem:**
When orders are sent from Shopify/WooCommerce → JTL FFN, they go to the warehouse for fulfillment. But once the warehouse ships the order, **we need to update the original store** with:
- ✅ Tracking number
- ✅ Shipping status
- ✅ Order completion status
- ✅ Customer notifications

**Without these workflows:**
- ❌ Customers don't get tracking numbers
- ❌ Orders stay in "processing" status forever
- ❌ No visibility into shipment status
- ❌ Poor customer experience

---

## 🔄 The Complete Order Flow

### **1. Order Creation (Store → JTL FFN)**
```
Shopify/WooCommerce Order Created
    ↓
Order Paid (after 3-4 days for bank transfers)
    ↓
Workflow: "Shopify/WooCommerce Orders → JTL FFN API"
    ↓
Order sent to JTL FFN warehouse
    ↓
Warehouse receives order
```

### **2. Order Fulfillment (JTL FFN)**
```
Warehouse picks and packs order
    ↓
Warehouse ships order
    ↓
JTL FFN API updated with:
  - trackingNumber
  - status: "Shipped" or "Completed"
  - carrier information
```

### **3. Order Updates (JTL FFN → Store)** ⭐ **THESE WORKFLOWS**
```
JTL FFN API has tracking info
    ↓
Workflow: "JTL FFN API → Shopify/WooCommerce Order Updates"
    ↓
Store updated with:
  - Tracking number
  - Fulfillment status
  - Customer notification
    ↓
Customer receives tracking email! ✅
```

---

## 📋 What These Workflows Do

### **Workflow 1: JTL FFN API → Shopify Order Updates**
**File**: `02-api-to-shopify-order-updates.json`

**Purpose**: Update Shopify orders when JTL FFN ships them

**What It Does:**
1. **Fetches shipped/completed orders** from JTL FFN API (every 10 minutes)
2. **Filters Shopify orders only** (by `salesChannel === "Shopify"`)
3. **Adds tracking to Shopify**:
   - Creates fulfillment with tracking number
   - Sets carrier information
   - Notifies customer
4. **Closes completed orders**:
   - Marks order as closed
   - Archives order
5. **Logs all actions**

**Key Features:**
- ✅ Only processes Shopify orders
- ✅ Only processes orders with tracking numbers
- ✅ Automatic customer notifications
- ✅ Error handling & logging

---

### **Workflow 2: JTL FFN API → WooCommerce Order Updates**
**File**: `04-api-to-woocommerce-order-updates.json`

**Purpose**: Update WooCommerce orders when JTL FFN ships them

**What It Does:**
1. **Fetches shipped/completed orders** from JTL FFN API (every 10 minutes)
2. **Filters WooCommerce orders only** (by `salesChannel === "WooCommerce"`)
3. **Adds tracking to WooCommerce**:
   - Updates order metadata with tracking info
   - Adds customer note with tracking details
   - Updates order status
4. **Completes orders**:
   - Sets status to "completed"
   - Adds completion note
5. **Logs all actions**

**Key Features:**
- ✅ Only processes WooCommerce orders
- ✅ Only processes orders with tracking numbers
- ✅ Customer notifications via order notes
- ✅ Error handling & logging

---

## 🔍 Platform Filtering

### **How Orders Are Identified:**

When orders are created in JTL FFN, they include:
```json
{
  "salesChannel": "Shopify"  // or "WooCommerce"
}
```

**NOT** `platform` field (that's for products)!

### **Filtering Logic:**

**Shopify Workflow:**
- Checks `salesChannel === "Shopify"`
- Fallback: `platform === "shopify"` (for older orders)
- Also requires `trackingNumber` to exist

**WooCommerce Workflow:**
- Checks `salesChannel === "WooCommerce"`
- Fallback: `platform === "woocommerce"` (for older orders)
- Also requires `trackingNumber` and `status === "Shipped"` or `"Completed"`

---

## 📊 Workflow Comparison

| Feature | Shopify Workflow | WooCommerce Workflow |
|---------|-----------------|---------------------|
| **Trigger** | Every 10 minutes | Every 10 minutes |
| **Filter By** | `salesChannel === "Shopify"` | `salesChannel === "WooCommerce"` |
| **Tracking Update** | Fulfillment API | Order metadata + notes |
| **Customer Notification** | Automatic (Shopify) | Order note (customer-visible) |
| **Order Completion** | Close + Archive | Status = "completed" |
| **Error Handling** | ✅ Yes | ✅ Yes |

---

## ✅ Benefits

### **For Customers:**
- ✅ Receive tracking numbers automatically
- ✅ Know when orders ship
- ✅ Better customer experience
- ✅ Reduced support inquiries

### **For Store Owners:**
- ✅ Orders automatically updated
- ✅ No manual tracking entry needed
- ✅ Complete order lifecycle tracking
- ✅ Professional fulfillment process

### **For Warehouse:**
- ✅ Single source of truth (JTL FFN)
- ✅ Updates flow back to stores automatically
- ✅ No manual communication needed

---

## 🔧 Technical Details

### **API Endpoints Used:**

**JTL FFN API:**
- `GET /api/v1/merchant/outbounds?status=Shipped,Completed`
- Returns orders with tracking information

**Shopify API:**
- `POST /admin/api/2024-01/orders/{id}/fulfillments.json`
- `POST /admin/api/2024-01/orders/{id}/close.json`

**WooCommerce API:**
- `PUT /wp-json/wc/v3/orders/{id}`
- `POST /wp-json/wc/v3/orders/{id}/notes`

### **Data Flow:**

```
JTL FFN Order Response:
{
  "merchantOutboundNumber": "12345",  // Shopify/WooCommerce order ID
  "salesChannel": "Shopify",           // Platform identifier
  "trackingNumber": "DHL123456789",
  "status": "Shipped",
  "carrier": "DHL",
  "trackingUrl": "https://..."
}
    ↓
Filter by salesChannel
    ↓
Update Store Order
    ↓
Customer Notified ✅
```

---

## ⚠️ Important Notes

### **Why Separate Workflows?**
- Different API structures (Shopify vs WooCommerce)
- Different update methods (fulfillment vs metadata)
- Different notification systems
- Easier to maintain and debug

### **Why Poll Every 10 Minutes?**
- JTL FFN doesn't send webhooks for order updates
- Polling ensures timely updates
- 10 minutes is a good balance (not too frequent, not too slow)

### **Why Filter by Platform?**
- Prevents Shopify workflow from trying to update WooCommerce orders
- Prevents WooCommerce workflow from trying to update Shopify orders
- Avoids API errors and wasted calls
- Ensures correct platform-specific updates

---

## 📝 Summary

**Question**: "Why do we need order update workflows?"

**Answer**: 
- Orders go Store → JTL FFN (warehouse)
- Warehouse ships orders
- **We need to update stores with tracking info** ← These workflows do this!
- Customers get tracking numbers automatically
- Orders are marked as shipped/completed
- Complete order lifecycle tracking

**Result**: Seamless order fulfillment with automatic customer notifications! 🎯

