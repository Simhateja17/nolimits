# QUICK FIX: Shopify Inventory Sync Connection Error

## ⚡ TL;DR - What Changed

**Problem**: "The connection cannot be established" error at "Get Location ID" node

**Solution**: 
1. ✅ Replaced HTTP Request GraphQL with **native Shopify node**
2. ✅ Changed GraphQL URL from full path to **relative path**
3. ✅ Added automatic **ID format conversion** (numeric → GID)

---

## 🔧 Apply the Fix (3 Steps)

### Step 1: Reimport the Workflow
1. Delete old workflow in n8n
2. Import updated `09-inventory-sync-jtl-to-shopify.json`
3. Keep your Shopify credential as-is

### Step 2: Verify Credential Format
Your Shopify OAuth2 credential should look like:
```
Shop Domain: your-store.myshopify.com
Access Token: shpat_xxxxxxxxxxxxx
API Version: 2025-01 (or latest)
```
**Important**: Domain format is `store.myshopify.com` (NO `https://`)

### Step 3: Test the Flow
Execute these nodes in order:

1. **"Get Stock from JTL FFN"** → Should return products with stock
2. **"Get Shopify Product by SKU"** → Should find product in Shopify
3. **"Get Location"** → Should return location (no connection error!)
4. **"Prepare Mutation Data"** → Should show GID format IDs
5. **"Update Inventory (GraphQL)"** → Should update stock successfully

---

## 🎯 What Each Node Does Now

| Node | Type | What Changed |
|------|------|--------------|
| **Get Location** | Shopify Node | ✅ Now uses native node (was HTTP Request) |
| **Prepare Mutation Data** | Code | ✅ Auto-converts IDs to GID format |
| **Update Inventory** | HTTP Request | ✅ Uses relative URL (was full URL) |

---

## ✅ Expected Success Output

### After "Get Location" Node:
```json
{
  "id": 67890123456789,
  "name": "My Store",
  "active": true,
  "admin_graphql_api_id": "gid://shopify/Location/67890123456789"
}
```

### After "Prepare Mutation Data" Node:
```json
{
  "inventoryItemId": "gid://shopify/InventoryItem/12345678901234567",
  "locationId": "gid://shopify/Location/67890123456789",
  "merchantSku": "PRODUCT-SKU",
  "newQuantity": 10
}
```

### After "Update Inventory (GraphQL)" Node:
```json
{
  "data": {
    "inventorySetQuantities": {
      "inventoryAdjustmentGroup": { "reason": "correction" },
      "userErrors": []
    }
  }
}
```

---

## ❌ If You Still Get Errors

### Error: "No locations found"
- Go to Shopify Admin → Settings → Locations
- Ensure at least one location exists and is active

### Error: "Access denied"
- Your app needs `write_inventory` permission
- See: `SHOPIFY_FORBIDDEN_ERROR_FIX.md`

### Error: "Invalid GID"
- Check "Prepare Mutation Data" output
- IDs must start with `gid://shopify/`

---

## 📊 Workflow Flow (Updated)

```
Schedule Trigger
    ↓
Get Stock from JTL FFN
    ↓
Split Products
    ↓
Filter Shopify Products Only
    ↓
Get Shopify Product by SKU
    ↓
Extract Inventory Item ID
    ↓
Get Location ← FIXED (now native Shopify node)
    ↓
Prepare Mutation Data ← FIXED (adds GID format)
    ↓
Update Inventory (GraphQL) ← FIXED (relative URL)
    ↓
Log Success / Error Handler
```

---

## 📚 Full Documentation

- **Complete Setup**: `SHOPIFY_INVENTORY_SYNC_SETUP.md`
- **Permission Fix**: `SHOPIFY_FORBIDDEN_ERROR_FIX.md`
- **Connection Fix**: `SHOPIFY_CONNECTION_ERROR_FIX.md` (this file's detailed version)

---

## 🚀 Ready to Use

After importing the updated workflow:
1. ✅ No connection errors
2. ✅ No domain configuration needed
3. ✅ Proper GraphQL ID formats
4. ✅ Works with `write_inventory` permission

**Activate the workflow and it will sync inventory every 15 minutes!**
