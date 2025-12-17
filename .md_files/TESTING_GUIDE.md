# FFN Integration - Complete Testing Guide

## 🧪 Testing Overview

This guide will help you test all N8N workflows systematically to ensure everything works correctly before going live.

**Estimated Testing Time**: 2-3 hours for complete testing

---

## 📋 Pre-Testing Checklist

Before you start testing, verify:

- [ ] All credentials are configured in N8N
  - [ ] JTL FFN API credentials (tested and working)
  - [ ] Shopify credentials (tested and working)
  - [ ] WooCommerce credentials (tested and working)
- [ ] All workflows are imported into N8N
- [ ] All workflows are activated
- [ ] You have access to:
  - [ ] Shopify admin panel
  - [ ] WooCommerce admin panel
  - [ ] JTL FFN API dashboard/portal
- [ ] Test data ready (test products, test orders)

---

## 🔍 Testing Strategy

### Phase 1: Individual Workflow Testing
Test each workflow in isolation to verify basic functionality.

### Phase 2: Integration Testing
Test workflows working together (orders → API → updates).

### Phase 3: Edge Cases
Test error scenarios, missing data, etc.

### Phase 4: End-to-End Testing
Complete order lifecycle from creation to fulfillment.

---

## 📦 TEST 1: Shopify Orders → FFN API

### Objective
Verify new orders from Shopify sync to FFN API correctly.

### Steps

1. **Create Test Order in Shopify**
   - Go to Shopify admin → Orders → Create order
   - Add test products (use existing products or create test products)
   - Set customer details
   - Set shipping address
   - Complete order (status: Pending or Processing)

2. **Execute Workflow Manually**
   - Open N8N workflow: `01-shopify-orders-to-api.json`
   - Click "Execute Workflow" button
   - Watch execution progress

3. **Verify in N8N**
   - Check each node is green ✅
   - Review data in each node:
     - "Get Shopify Orders" - Should show your test order
     - "Transform Order Data" - Check transformed data looks correct
     - "Send Order to JTL FFN API" - Should show success response

4. **Verify in FFN API**
   - Check FFN API dashboard/portal
   - Look for new order with matching order number
   - Verify order details:
     - Order number matches
     - Customer email matches
     - Total amount matches
     - Line items match
     - Shipping address matches

### Expected Results

✅ Order appears in FFN API within 5 minutes (or immediately if manual execution)
✅ Order data is complete and accurate
✅ Order status is correct
✅ All line items are present

### Common Issues

**Issue**: Order not appearing in FFN API
- **Check**: API credentials are correct
- **Check**: API endpoint URL is correct
- **Check**: Order transformation is working (review Transform node output)
- **Check**: FFN API logs for errors

**Issue**: Missing order data
- **Check**: Shopify order has all required fields
- **Check**: Transformation code is handling all fields
- **Check**: API response for any validation errors

---

## 📦 TEST 2: WooCommerce Orders → FFN API

### Objective
Verify new orders from WooCommerce sync to FFN API correctly.

### Steps

1. **Create Test Order in WooCommerce**
   - Go to WooCommerce → Orders → Add order
   - Add test products
   - Set customer details
   - Set shipping address
   - Set order status: Processing

2. **Execute Workflow Manually**
   - Open N8N workflow: `03-woocommerce-orders-to-api.json`
   - Click "Execute Workflow"
   - Watch execution

3. **Verify in N8N**
   - All nodes should be green ✅
   - Check transformed data looks correct

4. **Verify in FFN API**
   - Check order appears in FFN API
   - Verify all data is correct

### Expected Results

✅ Order syncs to FFN API
✅ Data is complete and accurate
✅ Platform identifier is "woocommerce"

---

## 📦 TEST 3: FFN API → Shopify Order Updates (Tracking)

### Objective
Verify tracking numbers from FFN API update Shopify orders.

### Steps

1. **Add Tracking in FFN API**
   - Find the test order you created in Test 1
   - Add tracking number: `TEST123456789`
   - Add carrier: `DHL` (or your carrier)
   - Add tracking URL (optional): `https://www.dhl.com/track?tracking=TEST123456789`
   - Update order status to "Shipped" or "Completed"

2. **Execute Workflow Manually**
   - Open N8N workflow: `02-api-to-shopify-order-updates.json`
   - Click "Execute Workflow"

3. **Verify in Shopify**
   - Go to Shopify admin → Orders
   - Find your test order
   - Check Fulfillments section:
     - Tracking number should be present
     - Carrier should be shown
     - Tracking URL should be clickable (if provided)

4. **Check Customer Email**
   - Verify customer received tracking email (if enabled)
   - Check email contains tracking information

### Expected Results

✅ Tracking number appears in Shopify order
✅ Carrier is displayed correctly
✅ Tracking URL is clickable
✅ Customer receives email notification (if enabled)

### Common Issues

**Issue**: Tracking not updating
- **Check**: Order ID mapping is correct
- **Check**: FFN API has tracking data
- **Check**: Shopify API permissions include fulfillments
- **Check**: Order is not already fulfilled

---

## 📦 TEST 4: FFN API → WooCommerce Order Updates

### Objective
Verify tracking numbers update WooCommerce orders.

### Steps

1. **Add Tracking in FFN API**
   - Find WooCommerce test order from Test 2
   - Add tracking information
   - Update status

2. **Execute Workflow**
   - Open: `04-api-to-woocommerce-order-updates.json`
   - Execute manually

3. **Verify in WooCommerce**
   - Go to WooCommerce → Orders
   - Find test order
   - Check order meta:
     - Tracking number should be in meta data
     - Tracking carrier should be present
   - Check order notes:
     - Customer note with tracking info should be added

### Expected Results

✅ Tracking info appears in order meta
✅ Customer note added with tracking details
✅ Order status updated (if applicable)

---

## 📦 TEST 5: Order Completion/Closure

### Objective
Verify orders are closed/completed when FFN API marks them complete.

### Steps

1. **Mark Order Complete in FFN API**
   - Find test order
   - Update status to "Completed"

2. **Execute Update Workflow**
   - Run: `02-api-to-shopify-order-updates.json` (Shopify)
   - Or: `04-api-to-woocommerce-order-updates.json` (WooCommerce)

3. **Verify Order Closure**
   - **Shopify**: Check order is closed/archived
   - **WooCommerce**: Check order status is "Completed"

### Expected Results

✅ Shopify orders are closed/archived
✅ WooCommerce orders are marked completed
✅ Customer receives completion notification

---

## 📦 TEST 6: Product Sync - Shopify → FFN API

### Objective
Verify products sync from Shopify to FFN API.

### Steps

1. **Create Test Product in Shopify**
   - Go to Products → Add product
   - Add product details:
     - Title: "Test Product Sync"
     - Description: "Testing product sync"
     - Price: $29.99
     - SKU: `TEST-PROD-001`
     - Inventory: 50 units
   - Add variants if needed (size, color, etc.)
   - Add product images
   - Save product

2. **Execute Product Sync Workflow**
   - Open: `05-shopify-products-sync.json`
   - Execute manually

3. **Verify in N8N**
   - Check transformation includes:
     - Product title
     - Description
     - Variants
     - Images
     - Pricing
     - SKU

4. **Verify in FFN API**
   - Check product appears in FFN API
   - Verify all product data is correct
   - Check variants are synced
   - Verify images are present

### Expected Results

✅ Product appears in FFN API
✅ All variants are synced
✅ Images are transferred
✅ Pricing is correct
✅ SKU matches

---

## 📦 TEST 7: Product Sync - WooCommerce → FFN API

### Objective
Verify WooCommerce products sync correctly.

### Steps

1. **Create Test Product in WooCommerce**
   - Go to Products → Add New
   - Add product details
   - Set SKU, price, stock
   - Save product

2. **Execute Workflow**
   - Open: `06-woocommerce-products-sync.json`
   - Execute manually

3. **Verify**
   - Check product in FFN API
   - Verify all data is correct

### Expected Results

✅ Product syncs correctly
✅ Simple and variable products work
✅ Stock quantities are correct

---

## 📦 TEST 8: Inventory Sync - FFN API → Stores

### Objective
Verify inventory updates from FFN API sync to both stores.

### Steps

1. **Update Stock in FFN API**
   - Find a product in FFN API
   - Update stock quantity (e.g., change from 50 to 30)

2. **Execute Inventory Sync**
   - Open: `07-inventory-sync-api-to-stores.json`
   - Execute manually

3. **Verify in Shopify**
   - Go to Products
   - Find the product
   - Check inventory quantity matches FFN API

4. **Verify in WooCommerce**
   - Go to Products
   - Find the product
   - Check stock quantity matches FFN API

### Expected Results

✅ Shopify inventory updates correctly
✅ WooCommerce inventory updates correctly
✅ Both stores show same stock level
✅ Stock status updates (in stock/out of stock)

### Common Issues

**Issue**: Inventory not updating
- **Check**: Product ID mapping is correct
- **Check**: Store credentials have inventory write permissions
- **Check**: Variant ID matching (for variable products)

---

## 📦 TEST 9: Multi-Store Inventory Sharing

### Objective
Verify B2C and B2B stores share inventory correctly.

### Steps

1. **Check Initial Stock**
   - Note current stock in FFN API: e.g., 100 units

2. **Create Order in B2C Store**
   - Create order for 10 units
   - Verify order syncs to FFN API

3. **Check Stock After B2C Order**
   - FFN API should show: 90 units (100 - 10)
   - Run inventory sync workflow
   - B2B store should show: 90 units

4. **Create Order in B2B Store**
   - Create order for 20 units
   - Verify order syncs to FFN API

5. **Check Stock After B2B Order**
   - FFN API should show: 70 units (90 - 20)
   - Run inventory sync workflow
   - B2C store should show: 70 units

### Expected Results

✅ Both stores share same inventory pool
✅ Stock decreases correctly when orders are placed
✅ Both stores see updated stock after sync

---

## 📦 TEST 10: Safety Stock Calculation

### Objective
Verify safety stock is calculated correctly.

### Steps

1. **Set Up Safety Stock Rules**
   - Use admin dashboard or config file
   - Set global safety stock: 10 units
   - Set product-specific: SKU `TEST-PROD-001`, B2C store: 15 units

2. **Check FFN API Stock**
   - Product has 100 units in FFN API

3. **Run Inventory Sync**
   - Execute inventory sync workflow

4. **Verify Safety Stock Applied**
   - **B2C Store** (with specific rule):
     - Should show: 85 units (100 - 15)
   - **B2B Store** (no specific rule):
     - Should show: 90 units (100 - 10 global)

### Expected Results

✅ Safety stock is deducted correctly
✅ Product-specific rules override global
✅ Different stores can have different safety stock for same product

---

## 📦 TEST 11: Order Notes Transfer

### Objective
Verify order notes sync from stores to FFN API.

### Steps

1. **Add Note to Shopify Order**
   - Go to order in Shopify
   - Add admin note: "Test note for FFN sync"
   - Add customer note: "Thank you for your order"

2. **Execute Order Sync**
   - Run: `01-shopify-orders-to-api.json`

3. **Verify in FFN API**
   - Check order in FFN API
   - Verify notes are present:
     - Admin note
     - Customer note

4. **Repeat for WooCommerce**
   - Add notes to WooCommerce order
   - Sync and verify

### Expected Results

✅ Admin notes are transferred
✅ Customer notes are transferred
✅ Notes appear in FFN API

---

## 📦 TEST 12: Order Tags Transfer

### Objective
Verify order tags sync to FFN API (critical for delivery slip workflow).

### Steps

1. **Add Tag to Shopify Order**
   - Go to order in Shopify
   - Add tag: "b2b"
   - Add tag: "priority"

2. **Execute Order Sync**
   - Run: `01-shopify-orders-to-api.json`

3. **Verify in FFN API**
   - Check order in FFN API
   - Verify tags array includes: ["b2b", "priority"]

4. **Test Delivery Slip Workflow**
   - Verify your FFN workflow detects "b2b" tag
   - Verify delivery slip is printed automatically

### Expected Results

✅ Tags are transferred to FFN API
✅ Tags array is correct
✅ FFN workflow can detect tags
✅ Delivery slip prints automatically for "b2b" tagged orders

---

## 📦 TEST 13: Shipping Method Mapping

### Objective
Verify shipping methods are mapped correctly.

### Steps

1. **Set Up Mapping**
   - Configure shipping method mapping:
     - "Standard Shipping" → "ffn-standard"
     - "Express Shipping" → "ffn-express"

2. **Create Order with Shipping Method**
   - Create order with "Standard Shipping"
   - Sync order to FFN API

3. **Verify Mapping**
   - Check order in FFN API
   - Verify shipping method is "ffn-standard" (not "Standard Shipping")

### Expected Results

✅ Shipping methods are mapped correctly
✅ FFN API receives mapped method
✅ Default fallback works if mapping not found

---

## 📦 TEST 14: Error Handling

### Objective
Verify workflows handle errors gracefully.

### Steps

1. **Test Invalid Credentials**
   - Temporarily break API credentials
   - Execute workflow
   - Verify error is logged, not crashed

2. **Test Missing Data**
   - Create order with missing required fields
   - Verify workflow handles gracefully

3. **Test API Rate Limits**
   - Execute workflows multiple times rapidly
   - Verify retry logic works

### Expected Results

✅ Errors are logged
✅ Workflows don't crash
✅ Retry logic works
✅ Failed items are tracked

---

## 📦 TEST 15: End-to-End Order Lifecycle

### Objective
Test complete order flow from creation to fulfillment.

### Steps

1. **Create Order in Store**
   - Create order in Shopify/WooCommerce
   - Add products, customer, shipping

2. **Order Syncs to FFN API**
   - Wait for automatic sync (or execute manually)
   - Verify order in FFN API

3. **Process Order in FFN**
   - Fulfill order in FFN system
   - Add tracking number
   - Mark as shipped

4. **Tracking Updates Store**
   - Wait for update workflow (or execute manually)
   - Verify tracking in store

5. **Order Completes**
   - Mark complete in FFN API
   - Verify order closes in store
   - Verify customer receives notifications

### Expected Results

✅ Complete order lifecycle works end-to-end
✅ All steps execute correctly
✅ Customer receives all notifications
✅ Data stays consistent across systems

---

## 📊 Testing Checklist

Use this checklist to track your testing progress:

### Orders
- [ ] Shopify orders sync to FFN API
- [ ] WooCommerce orders sync to FFN API
- [ ] Order data is complete and accurate
- [ ] Order notes are transferred
- [ ] Order tags are transferred
- [ ] Shipping methods are mapped correctly

### Order Updates
- [ ] Tracking numbers update Shopify
- [ ] Tracking numbers update WooCommerce
- [ ] Tracking URLs are clickable
- [ ] Customer receives email notifications
- [ ] Orders close when completed

### Products
- [ ] Shopify products sync to FFN API
- [ ] WooCommerce products sync to FFN API
- [ ] Product variants sync correctly
- [ ] Product images transfer
- [ ] Product updates work

### Inventory
- [ ] Inventory syncs from FFN API to stores
- [ ] Multi-store inventory sharing works
- [ ] Safety stock calculation works
- [ ] Stock status updates correctly
- [ ] Variant inventory works

### Error Handling
- [ ] Errors are logged
- [ ] Retry logic works
- [ ] Workflows don't crash on errors

### End-to-End
- [ ] Complete order lifecycle works
- [ ] All workflows work together
- [ ] Data consistency maintained

---

## 🐛 Troubleshooting Common Issues

### Orders Not Syncing

**Symptoms**: Orders not appearing in FFN API

**Checks**:
1. Verify credentials are correct
2. Check workflow is activated
3. Review execution logs in N8N
4. Check filter conditions (might be filtering out orders)
5. Verify API endpoint URL is correct
6. Check FFN API logs for errors

**Solutions**:
- Test credentials manually
- Check order status (might be filtering fulfilled orders)
- Review transformation code output
- Verify API permissions

### Inventory Not Updating

**Symptoms**: Stock levels not syncing to stores

**Checks**:
1. Verify store credentials have inventory write permissions
2. Check product ID mapping is correct
3. Verify variant ID matching (for variable products)
4. Check Shopify location ID is set
5. Review inventory sync workflow logs

**Solutions**:
- Update store credentials with proper permissions
- Verify product IDs match between systems
- Check variant mapping logic

### Tracking Not Updating

**Symptoms**: Tracking numbers not appearing in stores

**Checks**:
1. Verify FFN API has tracking data
2. Check order ID mapping is correct
3. Verify store credentials have fulfillment permissions
4. Check order is not already fulfilled
5. Review update workflow logs

**Solutions**:
- Verify tracking data in FFN API
- Check order ID matches
- Ensure proper API permissions

### Products Not Syncing

**Symptoms**: Products not appearing in FFN API

**Checks**:
1. Verify product sync workflow is running
2. Check product has required fields (SKU, title)
3. Review transformation code
4. Check API response for validation errors

**Solutions**:
- Ensure products have SKUs
- Check required fields are present
- Review API validation requirements

---

## 📝 Test Data Examples

### Test Order Data

**Shopify Order**:
- Order Number: TEST-001
- Customer Email: test@example.com
- Products: 2x Test Product ($29.99 each)
- Total: $59.98
- Shipping: Standard Shipping
- Tags: ["b2b", "test"]

**WooCommerce Order**:
- Order Number: #1001
- Customer Email: test@example.com
- Products: 1x Test Product ($29.99)
- Total: $29.99
- Shipping: Flat Rate

### Test Product Data

**Shopify Product**:
- Title: "Test Product Sync"
- SKU: "TEST-PROD-001"
- Price: $29.99
- Inventory: 50 units
- Variants: Size (S, M, L)

**WooCommerce Product**:
- Name: "Test Product"
- SKU: "TEST-PROD-002"
- Price: $19.99
- Stock: 30 units

---

## ✅ Sign-Off

After completing all tests:

- [ ] All workflows tested and working
- [ ] All edge cases tested
- [ ] Error handling verified
- [ ] End-to-end flow confirmed
- [ ] Documentation updated
- [ ] Ready for production deployment

**Tested by**: _________________  
**Date**: _________________  
**Status**: ✅ Ready for Production / ⚠️ Issues Found

---

## 🚀 Post-Testing Steps

1. **Document Any Issues**
   - Note any bugs or issues found
   - Document workarounds if needed

2. **Fix Critical Issues**
   - Address any blocking issues
   - Retest after fixes

3. **Optimize Workflows**
   - Adjust sync intervals if needed
   - Optimize for performance

4. **Prepare for Production**
   - Update production credentials
   - Set up monitoring
   - Configure alerts

5. **Go Live**
   - Activate all workflows
   - Monitor closely for first 24 hours
   - Be ready to troubleshoot

---

**Good luck with testing!** 🎯

If you encounter any issues not covered here, check the execution logs in N8N and review the workflow node outputs for detailed error messages.

