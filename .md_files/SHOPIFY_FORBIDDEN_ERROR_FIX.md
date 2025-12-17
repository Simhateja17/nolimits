# Shopify "Forbidden" Error - Quick Fix Guide

## The Error You're Seeing

```json
{
  "timestamp": "2025-11-23T13:41:54.749Z",
  "merchantSku": "unknown",
  "platform": "shopify",
  "action": "inventory_update_failed",
  "error": "Forbidden - perhaps check your credentials?"
}
```

---

## Root Cause

The **"Forbidden"** error occurs because:
1. ❌ Old workflow used REST API to update products → requires different permissions
2. ❌ REST API `PUT /admin/api/products/{id}.json` doesn't work well with `write_inventory` scope
3. ❌ Shopify expects GraphQL `inventorySetQuantities` mutation for inventory updates

---

## What Changed in the Fix

### Before (REST API - BROKEN)
```json
{
  "node": "Update Shopify Stock",
  "method": "PUT",
  "url": "/admin/api/products/{id}.json",
  "body": {
    "product": {
      "variants": [{"inventory_quantity": 10}]
    }
  }
}
```
**Result**: ❌ "Forbidden" error even with correct credentials

### After (GraphQL API - WORKING)
```graphql
mutation inventorySetQuantities($input: InventorySetQuantitiesInput!) {
  inventorySetQuantities(input: $input) {
    inventoryAdjustmentGroup { reason }
    userErrors { field message }
  }
}
```
**Result**: ✅ Works correctly with `write_inventory` permission

---

## How to Apply the Fix

### Option 1: Use Updated Workflow File (RECOMMENDED)
1. **Delete** the old `09-inventory-sync-jtl-to-shopify.json` workflow in n8n
2. **Import** the updated `09-inventory-sync-jtl-to-shopify.json` from your workspace
3. **Configure** credentials (same as before)
4. **Test** the workflow

### Option 2: Manual Update (If you made customizations)
You need to add these new nodes:

1. **Extract Inventory Item ID** (after "Get Shopify Product by SKU")
```javascript
const jtlProduct = $('Filter Shopify Products Only').item.json;
const shopifyProduct = $input.first().json;
const stockLevel = jtlProduct.stock?.stockLevel || 0;
const merchantSku = jtlProduct.merchantSku;

let inventoryItemId = null;
if (shopifyProduct.variants && shopifyProduct.variants.length > 0) {
  inventoryItemId = shopifyProduct.variants[0].inventory_item_id;
}

return {
  json: {
    inventoryItemId: inventoryItemId,
    merchantSku: merchantSku,
    newQuantity: stockLevel
  }
};
```

2. **Get Location ID** (GraphQL query)
```json
{
  "method": "POST",
  "url": "https://{{$credentials.shopDomain}}/admin/api/2025-01/graphql.json",
  "body": {
    "query": "query { locations(first: 1) { edges { node { id name } } } }"
  }
}
```

3. **Update Inventory (GraphQL)** (replaces old REST API call)
```json
{
  "method": "POST",
  "url": "https://{{$credentials.shopDomain}}/admin/api/2025-01/graphql.json",
  "body": {
    "query": "mutation inventorySetQuantities($input: InventorySetQuantitiesInput!) { ... }",
    "variables": {
      "input": {
        "reason": "correction",
        "name": "available",
        "quantities": [{
          "inventoryItemId": "gid://shopify/InventoryItem/12345...",
          "locationId": "gid://shopify/Location/67890...",
          "quantity": 10
        }]
      }
    }
  }
}
```

---

## Verify Your Credentials Still Work

### Test 1: Check Shopify App Permissions
1. Go to Shopify Admin → **Apps** → **[Your App]**
2. Click **"App configuration"**
3. Verify these scopes are checked:
   - ✅ `read_customers`
   - ✅ `write_inventory` ← CRITICAL
   - ✅ `read_inventory`
   - ✅ `read_orders`
   - ✅ `write_orders`
   - ✅ `read_products`

### Test 2: Regenerate Access Token (if needed)
If you recently added `write_inventory`:
1. In Shopify Admin → **Apps** → **[Your App]**
2. Click **"Uninstall"**
3. Reinstall the app
4. Copy the new access token
5. Update n8n credential with new token

---

## Testing the Fixed Workflow

### Quick Test Process
1. **Open** the workflow in n8n
2. **Click** "Execute Workflow" button (top right)
3. **Watch** the execution flow:
   ```
   ✅ Get Stock from JTL FFN
   ✅ Split Products
   ✅ Filter Shopify Products Only
   ✅ Get Shopify Product by SKU
   ✅ Extract Inventory Item ID
   ✅ Get Location ID
   ✅ Prepare Mutation Data
   ✅ Update Inventory (GraphQL)  ← Should succeed now
   ✅ Log Success
   ```

### Expected Success Output
```json
{
  "timestamp": "2025-11-23T14:00:00.000Z",
  "merchantSku": "YOUR-PRODUCT-SKU",
  "stockLevel": 10,
  "inventoryItemId": "gid://shopify/InventoryItem/12345678901234567",
  "locationId": "gid://shopify/Location/98765432109876543",
  "platform": "shopify",
  "action": "inventory_updated",
  "status": "success"
}
```

---

## Still Getting Errors?

### Error: "Access denied for inventorySetQuantities field"
**Cause**: Access token doesn't have `write_inventory` permission
**Fix**:
1. Add `write_inventory` scope to your Shopify app
2. Uninstall and reinstall the app
3. Update the access token in n8n

### Error: "Inventory item not found"
**Cause**: The `inventory_item_id` doesn't exist or product variant is archived
**Fix**:
1. Check that the product exists in Shopify
2. Ensure the variant is not archived
3. Run the product sync workflow first to create products

### Error: "Invalid locationId"
**Cause**: Store has no active locations
**Fix**:
1. Go to Shopify Admin → **Settings** → **Locations**
2. Ensure at least one location is active
3. Re-run the "Get Location ID" node

### Error: "Cannot read property 'variants' of undefined"
**Cause**: Shopify product not found by SKU
**Fix**:
1. Verify the SKU matches exactly between JTL FFN and Shopify
2. Check that product was created in Shopify
3. Ensure SKU is set on the Shopify product variant

---

## Key Differences: REST vs GraphQL

| Feature | REST API (Old) | GraphQL API (New) |
|---------|---------------|------------------|
| **Endpoint** | `/admin/api/products/{id}.json` | `/admin/api/graphql.json` |
| **Method** | PUT | POST |
| **Permission** | `write_products` | `write_inventory` |
| **Body** | Product object with variants | Mutation with variables |
| **Error Handling** | Generic HTTP errors | Detailed `userErrors` array |
| **Inventory Focus** | Updates entire product | Updates inventory only |
| **Recommended** | ❌ Deprecated for inventory | ✅ Shopify recommended |

---

## Summary

✅ **What was fixed:**
- Switched from REST API to GraphQL API
- Added proper inventory item ID extraction
- Added location ID query
- Used `inventorySetQuantities` mutation

✅ **Why it works now:**
- `write_inventory` permission is designed for GraphQL mutations
- `inventorySetQuantities` is the correct way to update stock
- Better error handling with `userErrors` field

✅ **What you need to do:**
1. Import the updated workflow file
2. Verify Shopify app has `write_inventory` permission
3. Test the workflow
4. Activate and monitor

---

## Need Help?

If you're still experiencing issues after following this guide:
1. **Check the workflow execution logs** in n8n for detailed error messages
2. **Test each node individually** to find where it fails
3. **Verify credentials** are correctly configured in n8n
4. **Read the full setup guide**: `SHOPIFY_INVENTORY_SYNC_SETUP.md`
