# 🧪 Testing Guide: Workflows 2 & 4

## Overview

**Workflow 2**: `02-api-to-shopify-order-updates.json` - JTL FFN API → Shopify Order Updates  
**Workflow 4**: `04-api-to-woocommerce-order-updates.json` - JTL FFN API → WooCommerce Order Updates

**Purpose**: These workflows sync tracking numbers and order status from JTL FFN back to Shopify/WooCommerce when orders are shipped.

---

## 📋 Prerequisites

Before testing, ensure you have:

- [ ] **JTL FFN OAuth2 credentials** configured in n8n
- [ ] **Shopify OAuth2 credentials** (for Workflow 2) or **WooCommerce API credentials** (for Workflow 4)
- [ ] At least **one order** that:
  - Was sent to JTL FFN from your store
  - Has been **shipped** or **completed** in JTL FFN
  - Has a **tracking number** in JTL FFN
  - Has the correct **salesChannel** (`"Shopify"` or `"WooCommerce"`)

---

## 🔍 Step 1: Verify Test Order in JTL FFN

### Check Order Status in JTL FFN

**Option A: JTL FFN Dashboard**
1. Log into JTL FFN dashboard
2. Go to **Outbounds** or **Orders**
3. Find your test order
4. Verify:
   - ✅ Status is **"Shipped"** or **"Completed"**
   - ✅ **Tracking number** is present
   - ✅ **salesChannel** is `"Shopify"` (for Workflow 2) or `"WooCommerce"` (for Workflow 4)
   - ✅ **merchantOutboundNumber** matches your store's order ID

**Option B: JTL FFN API**
```bash
GET https://ffn.api.jtl-software.com/api/v1/merchant/outbounds?status=Shipped,Completed&limit=10
```

**Expected Response:**
```json
{
  "items": [
    {
      "outboundId": "MERC02XXXX",
      "merchantOutboundNumber": "12345",  // ← Your store order ID
      "status": "Shipped",
      "trackingNumber": "1Z999AA10123456784",  // ← Must have this!
      "salesChannel": "Shopify",  // ← Must match your workflow
      "carrier": "DHL",
      "trackingUrl": "https://www.dhl.com/track?tracking=1Z999AA10123456784"
    }
  ]
}
```

**Required Fields for Testing:**
- ✅ `status`: `"Shipped"` or `"Completed"`
- ✅ `trackingNumber`: Non-empty string
- ✅ `salesChannel`: `"Shopify"` (Workflow 2) or `"WooCommerce"` (Workflow 4)
- ✅ `merchantOutboundNumber`: Your store's order ID

---

## 🧪 Step 2: Manual Testing (Recommended)

### Method 1: Execute Workflow Manually in n8n

1. **Open the workflow** in n8n:
   - Workflow 2: `02-api-to-shopify-order-updates.json`
   - Workflow 4: `04-api-to-woocommerce-order-updates.json`

2. **Temporarily disable the Schedule Trigger**:
   - Click on "Schedule Trigger" node
   - Disable it (or change interval to a long time like 24 hours)
   - This prevents automatic runs during testing

3. **Execute the workflow manually**:
   - Click **"Execute Workflow"** button
   - Watch the execution in real-time

4. **Check each node's output**:

   **Node 1: "Get Orders from JTL FFN API"**
   - Should return orders with status "Shipped" or "Completed"
   - Check if your test order appears in the response

   **Node 2: "Split Orders"**
   - Should extract individual orders from the response
   - Verify your test order is in the list

   **Node 3: "Filter [Shopify/WooCommerce] Orders with Tracking"**
   - Should filter by `salesChannel` and check for tracking number
   - Your test order should pass if:
     - `salesChannel` matches ("Shopify" or "WooCommerce")
     - `trackingNumber` exists and is not empty
     - `status` is "Shipped" or "Completed"

   **Node 4: "Get [Shopify/WooCommerce] Order"**
   - Should fetch the order from your store using `merchantOutboundNumber`
   - Verify the order exists in your store

   **Node 5: "Update [Shopify/WooCommerce] Order"**
   - Should add tracking number and update fulfillment status
   - Check for success response

5. **Verify in your store**:
   - **Shopify**: Check order fulfillment - should show tracking number
   - **WooCommerce**: Check order notes and meta data - should have tracking info

---

## 🧪 Step 3: Test with Real Order Flow

### Complete End-to-End Test

1. **Create a test order** in your store:
   - Add a product to cart
   - Complete checkout
   - Order should be in "processing" status (WooCommerce) or "paid" status (Shopify)

2. **Wait for order to sync to JTL FFN**:
   - The order should be sent via the order sync workflow
   - Verify in JTL FFN dashboard that order exists

3. **Simulate shipping in JTL FFN**:
   - **Option A**: Wait for real shipment (if testing with real warehouse)
   - **Option B**: Manually update order in JTL FFN API:
     ```bash
     PATCH https://ffn.api.jtl-software.com/api/v1/merchant/outbounds/{outboundId}
     {
       "status": "Shipped",
       "trackingNumber": "TEST123456789",
       "carrier": "DHL"
     }
     ```

4. **Run the update workflow**:
   - Execute Workflow 2 or 4 manually
   - Or wait for scheduled run (every 10 minutes)

5. **Verify updates**:
   - Check your store order - should have tracking number
   - Customer should receive tracking email (if configured)

---

## 🔧 Step 4: Debugging Common Issues

### Issue 1: No Orders Found

**Symptom**: "Get Orders from JTL FFN API" returns empty array

**Check:**
- ✅ Are there any orders with status "Shipped" or "Completed" in JTL FFN?
- ✅ Is the date filter too restrictive? (Workflow 4 has `createdFrom: last 7 days`)
- ✅ Are your JTL FFN credentials valid?

**Solution:**
- Temporarily remove date filter in Workflow 4:
  ```json
  // Remove this parameter:
  {
    "name": "createdFrom",
    "value": "={{ $now.minus({ days: 7 }).toISO() }}"
  }
  ```

### Issue 2: Orders Filtered Out

**Symptom**: Orders appear in "Split Orders" but not in "Filter [Platform] Orders"

**Check:**
- ✅ Does the order have `salesChannel` set correctly?
  - Workflow 2 needs: `salesChannel === "Shopify"`
  - Workflow 4 needs: `salesChannel === "WooCommerce"`
- ✅ Does the order have a `trackingNumber`?
- ✅ Is the order status "Shipped" or "Completed"?

**Solution:**
- Check the console logs in the filter node
- Verify order data in JTL FFN dashboard
- Ensure order was created with correct `salesChannel` when sent to JTL FFN

### Issue 3: Order Not Found in Store

**Symptom**: "Get [Shopify/WooCommerce] Order" returns 404 error

**Check:**
- ✅ Does the order exist in your store?
- ✅ Is `merchantOutboundNumber` the correct order ID?
- ✅ Are your store credentials valid?

**Solution:**
- Verify order ID in JTL FFN matches store order ID
- Check if order was deleted or cancelled in store
- Test with a known existing order ID

### Issue 4: Tracking Not Updated

**Symptom**: Workflow runs successfully but tracking doesn't appear in store

**Check:**
- ✅ Did the update node succeed? (Check for errors)
- ✅ Are you checking the right place in your store?
  - **Shopify**: Check "Fulfillments" section
  - **WooCommerce**: Check order notes and meta data
- ✅ Is the order already fulfilled? (Some stores block updates to fulfilled orders)

**Solution:**
- Check the "Update [Platform] Order" node output for errors
- Verify order status allows updates
- Check store logs for API errors

---

## 📊 Step 5: Verify Success

### Shopify (Workflow 2)

**Check Order in Shopify Admin:**
1. Go to **Orders** → Find your test order
2. Check **Fulfillments** section:
   - ✅ Should show fulfillment with tracking number
   - ✅ Should show carrier name
   - ✅ Should show tracking URL (if provided)
3. Check **Order Timeline**:
   - ✅ Should show "Fulfillment created" event
   - ✅ Customer should receive tracking email (if configured)

**API Verification:**
```bash
GET https://{shop}.myshopify.com/admin/api/2025-01/orders/{order_id}/fulfillments.json
```

**Expected Response:**
```json
{
  "fulfillments": [
    {
      "id": 123456789,
      "status": "success",
      "tracking_number": "1Z999AA10123456784",
      "tracking_company": "DHL",
      "tracking_url": "https://www.dhl.com/track?tracking=1Z999AA10123456784"
    }
  ]
}
```

### WooCommerce (Workflow 4)

**Check Order in WooCommerce Admin:**
1. Go to **WooCommerce** → **Orders** → Find your test order
2. Check **Order Notes**:
   - ✅ Should have note with tracking information
3. Check **Order Meta** (if using custom fields):
   - ✅ `tracking_number` meta field
   - ✅ `tracking_carrier` meta field
   - ✅ `tracking_url` meta field
4. Check **Order Status**:
   - ✅ Should be "completed" (if JTL FFN status was "Completed")

**API Verification:**
```bash
GET https://{store}/wp-json/wc/v3/orders/{order_id}
```

**Expected Response:**
```json
{
  "id": 12345,
  "status": "completed",
  "meta_data": [
    {
      "key": "tracking_number",
      "value": "1Z999AA10123456784"
    },
    {
      "key": "tracking_carrier",
      "value": "DHL"
    }
  ],
  "customer_note": "Tracking: 1Z999AA10123456784"
}
```

---

## 🎯 Step 6: Automated Testing (Optional)

### Create a Test Workflow

You can create a simple test workflow that:

1. **Creates a test order** in your store
2. **Sends it to JTL FFN** (via order sync workflow)
3. **Waits for it to be shipped** (or manually updates in JTL FFN)
4. **Runs the update workflow**
5. **Verifies tracking was added**

**Example Test Workflow Structure:**
```
1. Create Test Order (Shopify/WooCommerce)
   ↓
2. Wait for Order Sync (or trigger manually)
   ↓
3. Verify Order in JTL FFN
   ↓
4. Update Order in JTL FFN (set status: Shipped, add tracking)
   ↓
5. Execute Update Workflow (Workflow 2 or 4)
   ↓
6. Verify Tracking in Store
   ↓
7. Cleanup (delete test order)
```

---

## ✅ Testing Checklist

### Pre-Test Setup
- [ ] JTL FFN credentials configured
- [ ] Shopify/WooCommerce credentials configured
- [ ] Test order exists in JTL FFN
- [ ] Test order has status "Shipped" or "Completed"
- [ ] Test order has tracking number
- [ ] Test order has correct salesChannel

### During Test
- [ ] Workflow executes without errors
- [ ] "Get Orders from JTL FFN API" returns orders
- [ ] "Split Orders" extracts orders correctly
- [ ] "Filter [Platform] Orders" includes test order
- [ ] "Get [Platform] Order" finds order in store
- [ ] "Update [Platform] Order" succeeds

### Post-Test Verification
- [ ] Tracking number appears in store order
- [ ] Order status updated correctly
- [ ] Customer notification sent (if configured)
- [ ] No errors in workflow execution logs

---

## 🐛 Common Error Messages

### Error: "Order not found"
- **Cause**: Order doesn't exist in store or wrong order ID
- **Fix**: Verify `merchantOutboundNumber` matches store order ID

### Error: "Invalid salesChannel"
- **Cause**: Order was created with wrong salesChannel
- **Fix**: Re-send order with correct salesChannel, or manually update in JTL FFN

### Error: "Tracking number required"
- **Cause**: Order doesn't have tracking number in JTL FFN
- **Fix**: Add tracking number in JTL FFN dashboard or API

### Error: "Order already fulfilled"
- **Cause**: Order was already fulfilled in store
- **Fix**: Test with an unfulfilled order, or allow updates to fulfilled orders

---

## 📝 Test Data Examples

### Test Order for Workflow 2 (Shopify)
```json
{
  "outboundId": "MERC02TEST01",
  "merchantOutboundNumber": "12345",
  "status": "Shipped",
  "trackingNumber": "TEST123456789",
  "salesChannel": "Shopify",
  "carrier": "DHL",
  "trackingUrl": "https://www.dhl.com/track?tracking=TEST123456789"
}
```

### Test Order for Workflow 4 (WooCommerce)
```json
{
  "outboundId": "MERC02TEST02",
  "merchantOutboundNumber": "67890",
  "status": "Shipped",
  "trackingNumber": "TEST987654321",
  "salesChannel": "WooCommerce",
  "carrier": "UPS",
  "trackingUrl": "https://www.ups.com/track?tracking=TEST987654321"
}
```

---

## 🎓 Understanding the Workflow Logic

### Workflow 2 (Shopify) Flow:
```
1. Schedule Trigger (every 10 minutes)
   ↓
2. Get Orders from JTL FFN API
   - Query: status=Shipped,Completed
   - Filter: salesChannel=Shopify (in query)
   ↓
3. Split Orders (extract items array)
   ↓
4. Filter Shopify Orders with Tracking
   - Check: salesChannel === "Shopify"
   - Check: trackingNumber exists
   ↓
5. Get Shopify Order
   - Fetch order by merchantOutboundNumber
   ↓
6. Check if Order Completed
   - If status === "Completed": Close order
   - If status === "Shipped": Continue
   ↓
7. Create Fulfillment
   - Add tracking number
   - Add carrier info
   - Notify customer
```

### Workflow 4 (WooCommerce) Flow:
```
1. Schedule Trigger (every 10 minutes)
   ↓
2. Get Orders from JTL FFN API
   - Query: status=Shipped,Completed
   - Filter: salesChannel=WooCommerce (in query)
   - Date filter: last 7 days
   ↓
3. Split Orders (extract items array)
   ↓
4. Filter WooCommerce Orders with Tracking
   - Check: salesChannel === "WooCommerce"
   - Check: trackingNumber exists
   - Check: status is Shipped or Completed
   ↓
5. Get WooCommerce Order
   - Fetch order by merchantOutboundNumber
   ↓
6. Check if Order Completed
   - If status === "Completed": Complete order
   - If status === "Shipped": Continue
   ↓
7. Add Tracking Note
   - Add tracking to order notes
   - Add tracking to meta data
   ↓
8. Update Order Status
   - Set status based on JTL FFN status
```

---

## 💡 Tips for Successful Testing

1. **Start with a known good order**: Use an order that you know exists in both systems
2. **Check console logs**: Each node logs important information - check the execution logs
3. **Test one workflow at a time**: Don't test both workflows simultaneously
4. **Use test tracking numbers**: Use fake tracking numbers like "TEST123" for testing
5. **Verify credentials**: Make sure all API credentials are valid and have proper permissions
6. **Check date filters**: Workflow 4 only checks orders from last 7 days - adjust if needed
7. **Monitor for duplicates**: The workflow should handle duplicate updates gracefully

---

## 🚀 Quick Test Commands

### Test JTL FFN API Directly
```bash
# Get shipped orders
curl -X GET "https://ffn.api.jtl-software.com/api/v1/merchant/outbounds?status=Shipped,Completed&limit=10" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

### Test Shopify API
```bash
# Get order fulfillments
curl -X GET "https://{shop}.myshopify.com/admin/api/2025-01/orders/{order_id}/fulfillments.json" \
  -H "X-Shopify-Access-Token: YOUR_ACCESS_TOKEN"
```

### Test WooCommerce API
```bash
# Get order
curl -X GET "https://{store}/wp-json/wc/v3/orders/{order_id}" \
  -u "consumer_key:consumer_secret"
```

---

**Need Help?** Check the workflow execution logs in n8n for detailed error messages and node outputs.

