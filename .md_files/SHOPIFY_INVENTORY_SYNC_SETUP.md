# Shopify Inventory Sync Setup Guide

## Overview
This guide helps you set up the **JTL FFN → Shopify Inventory Sync** workflow that uses Shopify's **GraphQL API** with the `inventorySetQuantities` mutation to properly update inventory levels.

---

## Why GraphQL Instead of REST API?

The workflow was updated to use GraphQL because:
- ✅ **Proper Permission Handling**: Works correctly with `write_inventory` scope
- ✅ **Direct Inventory Updates**: Uses `inventorySetQuantities` mutation designed for inventory management
- ✅ **Better Error Messages**: GraphQL returns detailed `userErrors` for troubleshooting
- ✅ **Modern API**: Shopify recommends GraphQL for new integrations

**Old Approach (REST API)**: Updating product variants → ❌ "Forbidden" errors
**New Approach (GraphQL)**: Using inventory mutations → ✅ Works correctly

---

## Prerequisites

### 1. Shopify App Permissions
Your Shopify app MUST have these scopes:
- ✅ `write_inventory` (REQUIRED for updating stock)
- ✅ `read_inventory` (for querying inventory levels)
- ✅ `read_products` (for finding products by SKU)

### 2. Verify Your App Permissions
1. Go to your Shopify Partner Dashboard or Admin
2. Navigate to: **Apps** → **[Your App Name]** → **Configuration**
3. Check the **Scopes** section matches the image you provided:
   ```
   read_customers
   write_inventory  ← MOST IMPORTANT
   read_inventory
   read_orders
   write_orders
   read_products
   ```

### 3. Reinstall App if Needed
If you added `write_inventory` after creating the app:
1. **Uninstall** the app from the Shopify store
2. **Reinstall** it to apply the new permissions
3. Generate a **new access token**

---

## Workflow Setup

### Step 1: Import the Workflow
1. Open n8n Cloud
2. Go to **Workflows** → **Import from File**
3. Select: `09-inventory-sync-jtl-to-shopify.json`
4. Click **Import**

### Step 2: Configure Credentials

#### JTL FFN OAuth2 Credential
- **Type**: OAuth2 API
- **Credential Name**: `JTL FFN OAuth2`
- **Grant Type**: Authorization Code
- **Authorization URL**: `https://identity.jtl-software.com/connect/authorize`
- **Access Token URL**: `https://identity.jtl-software.com/connect/token`
- **Scope**: `ffn_api`
- **Client ID**: [Your JTL Client ID]
- **Client Secret**: [Your JTL Client Secret]

#### Shopify OAuth2 Credential
- **Type**: Shopify OAuth2 API
- **Credential Name**: `Shopify Account`
- **Shop Subdomain**: Your store domain (e.g., `my-store.myshopify.com`)
- **Access Token**: Your Shopify access token
- **API Version**: `2025-01`

### Step 3: Test Each Node

#### Test 1: Get Stock from JTL FFN
1. Click on **"Get Stock from JTL FFN"** node
2. Click **"Execute Node"**
3. ✅ Should return products with `stock.stockLevel` values

#### Test 2: Filter Shopify Products
1. Click on **"Filter Shopify Products Only"** node
2. Click **"Execute Node"**
3. ✅ Should only show products with `platform: "shopify"` attribute

#### Test 3: Get Shopify Product by SKU
1. Click on **"Get Shopify Product by SKU"** node
2. Click **"Execute Node"**
3. ✅ Should return Shopify product with variants array

#### Test 4: Extract Inventory Item ID
1. Click on **"Extract Inventory Item ID"** node
2. Click **"Execute Node"**
3. ✅ Should output:
   ```json
   {
     "inventoryItemId": "gid://shopify/InventoryItem/12345...",
     "productId": 8234567890123,
     "variantId": 45678901234567,
     "merchantSku": "YOUR-SKU",
     "newQuantity": 10
   }
   ```

#### Test 5: Get Location ID
1. Click on **"Get Location ID"** node
2. Click **"Execute Node"**
3. ✅ Should return GraphQL response with location:
   ```json
   {
     "data": {
       "locations": {
         "edges": [
           {
             "node": {
               "id": "gid://shopify/Location/67890...",
               "name": "Your Store Name"
             }
           }
         ]
       }
     }
   }
   ```

#### Test 6: Prepare Mutation Data
1. Click on **"Prepare Mutation Data"** node
2. Click **"Execute Node"**
3. ✅ Should combine all data:
   ```json
   {
     "inventoryItemId": "gid://shopify/InventoryItem/12345...",
     "locationId": "gid://shopify/Location/67890...",
     "productId": 8234567890123,
     "merchantSku": "YOUR-SKU",
     "newQuantity": 10
   }
   ```

#### Test 7: Update Inventory (GraphQL)
1. Click on **"Update Inventory (GraphQL)"** node
2. Click **"Execute Node"**
3. ✅ **Success Response**:
   ```json
   {
     "data": {
       "inventorySetQuantities": {
         "inventoryAdjustmentGroup": {
           "reason": "correction"
         },
         "userErrors": []
       }
     }
   }
   ```

4. ❌ **Error Response** (if permissions missing):
   ```json
   {
     "errors": [
       {
         "message": "Access denied for inventorySetQuantities field."
       }
     ]
   }
   ```

### Step 4: Activate the Workflow
1. Toggle **Active** switch at top of workflow
2. Schedule will run every 15 minutes
3. Monitor execution history for errors

---

## Common Issues & Solutions

### Issue 1: "Forbidden - perhaps check your credentials?"
**Cause**: Missing `write_inventory` permission
**Solution**:
1. Add `write_inventory` scope to your Shopify app
2. Reinstall the app in Shopify admin
3. Update the access token in n8n credentials

### Issue 2: "Access denied for inventorySetQuantities field"
**Cause**: Outdated access token without new permissions
**Solution**:
1. Generate new access token with `write_inventory`
2. Update Shopify OAuth2 credential in n8n

### Issue 3: "No locations found in Shopify store"
**Cause**: Store has no locations set up
**Solution**:
1. Go to Shopify Admin → **Settings** → **Locations**
2. Ensure at least one location exists and is active

### Issue 4: "No variants found for product"
**Cause**: Product in JTL FFN doesn't exist in Shopify
**Solution**:
1. Check that product SKU matches between systems
2. Ensure product was created in Shopify first
3. Run the product sync workflow first

### Issue 5: GraphQL returns userErrors
**Example**:
```json
{
  "userErrors": [
    {
      "field": ["quantities", "0", "inventoryItemId"],
      "message": "Inventory item not found"
    }
  ]
}
```
**Solution**:
- Verify the `inventoryItemId` exists in Shopify
- Check that the product variant is not archived
- Ensure inventory tracking is enabled for the variant

---

## Workflow Flow Diagram

```
┌─────────────────────────┐
│  Schedule Trigger       │  Every 15 minutes
│  (15 min interval)      │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│  Get Stock from JTL FFN │  Fetch products with stock levels
│  (HTTP Request)         │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│  Split Products         │  Convert array to items
│  (Code)                 │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│  Filter Shopify Only    │  Only process Shopify products
│  (Code)                 │  (check platform attribute)
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│  Get Shopify Product    │  Find by SKU in Shopify
│  (Shopify Node)         │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│  Extract Inventory Item │  Get inventory_item_id from variant
│  (Code)                 │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│  Get Location ID        │  Query first location via GraphQL
│  (HTTP GraphQL)         │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│  Prepare Mutation Data  │  Combine all IDs + quantity
│  (Code)                 │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│  Update Inventory       │  GraphQL inventorySetQuantities
│  (HTTP GraphQL)         │  mutation
└───────┬─────────┬───────┘
        │         │
    Success   Error
        │         │
        ▼         ▼
   ┌────────┐  ┌───────────┐
   │ Log    │  │ Error     │
   │ Success│  │ Handler   │
   └────────┘  └───────────┘
```

---

## GraphQL Mutation Details

The workflow uses this GraphQL mutation:

```graphql
mutation inventorySetQuantities($input: InventorySetQuantitiesInput!) {
  inventorySetQuantities(input: $input) {
    inventoryAdjustmentGroup {
      reason
    }
    userErrors {
      field
      message
    }
  }
}
```

With variables:
```json
{
  "input": {
    "reason": "correction",
    "name": "available",
    "quantities": [
      {
        "inventoryItemId": "gid://shopify/InventoryItem/12345...",
        "locationId": "gid://shopify/Location/67890...",
        "quantity": 10
      }
    ]
  }
}
```

---

## Monitoring & Logging

### Success Log Format
```json
{
  "timestamp": "2025-11-23T13:45:00.000Z",
  "merchantSku": "PRODUCT-SKU-123",
  "stockLevel": 10,
  "inventoryItemId": "gid://shopify/InventoryItem/12345...",
  "locationId": "gid://shopify/Location/67890...",
  "platform": "shopify",
  "action": "inventory_updated",
  "status": "success"
}
```

### Error Log Format
```json
{
  "timestamp": "2025-11-23T13:45:00.000Z",
  "merchantSku": "PRODUCT-SKU-123",
  "platform": "shopify",
  "action": "inventory_update_failed",
  "error": "Access denied for inventorySetQuantities field",
  "errorDetails": { ... }
}
```

---

## Best Practices

1. **Test with One Product First**: Manually trigger workflow with a single product before activating
2. **Monitor Executions**: Check n8n execution history daily for errors
3. **Set Up Alerts**: Configure n8n error notifications via email/Slack
4. **Rate Limiting**: Keep 15-minute interval to avoid Shopify API rate limits
5. **Archive Old Products**: Products not in use should be filtered out in JTL FFN

---

## Support

If you encounter issues:
1. Check n8n execution logs for detailed error messages
2. Verify all credentials are valid and have correct permissions
3. Test each node individually to isolate the problem
4. Review Shopify's GraphQL API documentation: https://shopify.dev/docs/api/admin-graphql

---

## Related Files
- `09-inventory-sync-jtl-to-shopify.json` - The main workflow file
- `05-shopify-products-sync.json` - Product creation workflow (run this first)
- `API_MAPPING_REFERENCE.md` - API field mappings
