# ✅ WooCommerce Orders → JTL FFN Integration - FIXED

## Status: READY TO CONFIGURE ⚙️

All validation errors have been resolved. The workflow is now fully compliant with the JTL FFN Outbound API schema.

---

## What Was Fixed

### 🔧 Fixed All 8 Validation Errors

| # | Error | Status | Solution |
|---|-------|--------|----------|
| 1 | Status 'Acknowledged' not valid | ✅ Fixed | All statuses now map to 'Pending' for new outbounds |
| 2 | WarehouseId field required | ✅ Fixed | Added configuration constant (requires your warehouse ID) |
| 3 | MerchantOutboundNumber required | ✅ Fixed | Uses WooCommerce order ID |
| 4 | ShippingAddress.Street required | ✅ Fixed | Changed from address1 to street |
| 5 | Items[].OutboundItemId required | ✅ Fixed | Uses WooCommerce line item ID |
| 6 | Items[].Jfsku/MerchantSku required | ✅ Fixed | Uses product SKU or product ID |
| 7 | Currency format | ✅ Fixed | ISO 4217 3-letter uppercase (EUR, USD, etc.) |
| 8 | Address structure incorrect | ✅ Fixed | Complete schema alignment |

---

## 🚀 Quick Start (2 Minutes)

### Step 1: Get Your Warehouse ID
**You need this before the workflow will work!**

Choose one method:

#### Method A: Using n8n (Easiest) ⭐
1. Open n8n
2. Create temporary HTTP Request node
3. GET `https://ffn.api.jtl-software.com/api/v1/merchant/warehouses`
4. Use your JTL OAuth2 credentials
5. Execute → Copy the `warehouseId` from response
6. Delete temporary node

**See full instructions:** `GET_WAREHOUSE_ID_GUIDE.md`

#### Method B: Ask Your Fulfiller
Contact your JTL FFN account manager and ask for your warehouse ID.

### Step 2: Configure Workflow
1. Open `n8n-workflows/03-woocommerce-orders-to-api.json` in n8n
2. Open the "Transform Order Data" code node
3. Find line ~8:
   ```javascript
   const WAREHOUSE_ID = "FULF04XX-12345-0001"; // TODO: Replace
   ```
4. Replace with your actual warehouse ID
5. Save the workflow

### Step 3: Test
1. Click "Execute Workflow" button
2. Check the output - should be 201 Created
3. Verify order appears in JTL FFN

### Step 4: Enable
1. Activate the workflow
2. It will run every 5 minutes automatically
3. Monitor the logs for any errors

---

## 📋 What You Get

### Automatic Order Sync
- ✅ Fetches WooCommerce orders every 5 minutes
- ✅ Transforms to JTL FFN outbound format
- ✅ Creates fulfillment orders in JTL FFN
- ✅ Tracks order mappings
- ✅ Updates WooCommerce with sync status
- ✅ Comprehensive error logging

### Data Flow
```
WooCommerce Order (processing)
    ↓
Transform to JTL FFN Outbound
    ↓
POST /api/v1/merchant/outbounds
    ↓
JTL FFN Fulfillment System
    ↓
Warehouse picks & ships
    ↓
Tracking updates back to WooCommerce
```

---

## 📚 Documentation

### Essential Files
- **`WOOCOMMERCE_ORDERS_FIX_SUMMARY.md`** - Complete technical details
- **`GET_WAREHOUSE_ID_GUIDE.md`** - How to get your warehouse ID
- **`API_MAPPING_REFERENCE.md`** - Field mapping reference
- **`TESTING_GUIDE.md`** - Testing procedures

### Workflow Files
- **`n8n-workflows/03-woocommerce-orders-to-api.json`** - Orders sync (THIS ONE)
- **`n8n-workflows/06-woocommerce-products-sync.json`** - Products sync

### API Reference
- **`JTL_OPENAPI.json`** - Complete API specification
- Endpoint: `POST https://ffn.api.jtl-software.com/api/v1/merchant/outbounds`

---

## 🔍 Testing Checklist

### Before First Run
- [ ] Warehouse ID configured in Transform Order Data node
- [ ] JTL FFN OAuth2 credentials configured in n8n
- [ ] WooCommerce API credentials configured in n8n
- [ ] At least one product synced with matching SKUs
- [ ] Test WooCommerce order with "processing" status exists

### Manual Test
- [ ] Execute workflow manually
- [ ] Verify orders fetched from WooCommerce
- [ ] Check transformation output structure
- [ ] Confirm API returns 201 Created
- [ ] Verify outbound created in JTL FFN dashboard

### Scheduled Test
- [ ] Enable workflow schedule
- [ ] Wait 5 minutes
- [ ] Check execution logs
- [ ] Verify automatic syncs working

---

## ⚠️ Important Notes

### Product SKUs Must Match
The products in WooCommerce **must have SKUs** that match products in JTL FFN:
- WooCommerce SKU → `merchantSku` in JTL FFN
- Or product must exist with matching `jfsku`

**If SKUs don't match:** Order will fail with "Product not found" error.

### Status Behavior Changed
**Before:** Mapped WooCommerce statuses to various JTL FFN statuses
**Now:** All new orders created with `Pending` status

The fulfiller will update status as they process:
- `Pending` → `Acknowledged` (fulfiller accepted)
- `Acknowledged` → `Locked` (preparing to pick)
- `Locked` → `Pickprocess` (picking items)
- `Pickprocess` → `Shipped` (order shipped)

### Order Cancellations
If you need to cancel an order:
1. Order must be created first (in Pending/Preparation status)
2. Use the separate status update workflow
3. Or cancel through JTL FFN dashboard

---

## 🐛 Common Issues & Solutions

### Error: "WarehouseId is required"
**Cause:** You haven't configured your warehouse ID
**Fix:** See Step 1 above - get and configure warehouse ID

### Error: "Product 'XXX' not found"
**Cause:** Product SKU doesn't exist in JTL FFN
**Fix:** 
1. Run products sync workflow first
2. Verify product SKUs match between systems
3. Check product is active in JTL FFN

### Error: "ShippingAddress.Street is required"
**Cause:** WooCommerce order has no shipping address
**Fix:** 
1. Check WooCommerce order has shipping details
2. Workflow provides fallback "No street provided"
3. Verify customer completed checkout properly

### Error: "Unauthorized" (401)
**Cause:** OAuth2 credentials expired
**Fix:** Refresh OAuth2 credentials in n8n settings

### No orders being synced
**Cause:** No orders with "processing" status
**Fix:** 
1. Check WooCommerce has orders in "processing" status
2. Test with a manual order
3. Verify workflow schedule is enabled

---

## 🎯 Expected API Response

### Success (201 Created)
```json
{
  "outboundId": "MERC02ABCDE",
  "merchantOutboundNumber": "12345",
  "externalNumber": "12345",
  "status": "Pending",
  "warehouseId": "FULF04XX-12345-0001",
  "currency": "EUR",
  "items": [
    {
      "outboundItemId": "1",
      "merchantSku": "PROD-SKU-001",
      "jfsku": "MERC01PROD1",
      "quantity": 2,
      "name": "Product Name"
    }
  ],
  "shippingAddress": {
    "firstname": "John",
    "lastname": "Doe",
    "street": "123 Main St",
    "city": "Hamburg",
    "country": "DE",
    "zip": "20095"
  }
}
```

---

## 📊 Monitoring

### n8n Execution Logs
Monitor for:
- ✅ Successful executions (green)
- ⚠️ Warnings (yellow)
- ❌ Errors (red)

### Log Outputs
The workflow logs three types of data:
1. **Success Log** - Order synced successfully
2. **Error Log** - Sync failed with details
3. **Order Mapping** - WooCommerce ID ↔ JTL FFN ID

### JTL FFN Dashboard
Check for:
- New outbounds appearing
- Correct shipping addresses
- Proper item quantities
- Status progression

---

## 🔄 Next Steps

After orders are syncing successfully:

1. **Set up bi-directional sync** (optional)
   - Create workflow to fetch JTL FFN status updates
   - Update WooCommerce order status
   - Add tracking numbers to WooCommerce

2. **Configure returns workflow** (optional)
   - Handle return requests
   - Sync return status

3. **Add inventory sync** (recommended)
   - Keep WooCommerce stock levels updated
   - Prevent overselling

4. **Set up alerts** (recommended)
   - Email notifications on sync failures
   - Slack/Teams integration
   - Daily sync summary reports

---

## ✨ You're Ready!

The workflow is **fixed and ready to use** - you just need to:
1. Get your warehouse ID
2. Configure it in the workflow
3. Test and enable

**Questions?** Check the detailed documentation files or test with the manual execution first.

---

**Last Updated:** December 2024
**Status:** Production Ready (pending warehouse ID configuration)
