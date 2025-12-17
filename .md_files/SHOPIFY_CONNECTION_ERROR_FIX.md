# Shop Domain Connection Error - FIXED

## The Error
```
"The connection cannot be established, this usually occurs due to an incorrect host (domain) value"
```

## Root Cause
The HTTP Request nodes were using `{{$credentials.shopDomain}}` which doesn't work properly in n8n's Shopify OAuth2 credential context. The shop domain needs to be handled by n8n's credential system internally.

---

## What Was Fixed

### ❌ Before (BROKEN)
```json
{
  "method": "POST",
  "url": "https://{{$credentials.shopDomain}}/admin/api/2025-01/graphql.json",
  "authentication": "predefinedCredentialType",
  "nodeCredentialType": "shopifyOAuth2Api"
}
```
**Problem**: `$credentials.shopDomain` doesn't resolve correctly

### ✅ After (FIXED)

#### 1. Get Location - Now Uses Native Shopify Node
```json
{
  "resource": "location",
  "operation": "getAll",
  "type": "n8n-nodes-base.shopify"
}
```
**Benefit**: Shopify node handles domain automatically

#### 2. Update Inventory - Uses Relative URL
```json
{
  "method": "POST",
  "url": "/admin/api/2025-01/graphql.json",
  "authentication": "predefinedCredentialType",
  "nodeCredentialType": "shopifyOAuth2Api"
}
```
**Benefit**: n8n's OAuth2 credential adds the base URL automatically

---

## Key Changes

### 1. **Get Location** Node
- **Changed from**: HTTP Request with GraphQL query
- **Changed to**: Native Shopify node (`resource: location`)
- **Why**: Native nodes handle shop domain automatically

### 2. **Prepare Mutation Data** Node
- **Added**: Automatic conversion of numeric IDs to GraphQL GID format
- **Example**: 
  - Location `12345` → `gid://shopify/Location/12345`
  - Inventory Item `67890` → `gid://shopify/InventoryItem/67890`
- **Why**: GraphQL mutations require GID format

### 3. **Update Inventory (GraphQL)** Node
- **Changed from**: Full URL with credential variable
- **Changed to**: Relative URL path only
- **Why**: OAuth2 credential handler adds base URL

---

## How n8n Shopify Credentials Work

### Shopify OAuth2 Credential Structure
When you configure a Shopify OAuth2 credential in n8n:
```
Shop Subdomain: my-store.myshopify.com
Access Token: shpat_xxxxx...
```

### How Different Node Types Use It

| Node Type | URL Handling | Example |
|-----------|--------------|---------|
| **Native Shopify Node** | Automatic | Just specify `resource: "product"` |
| **HTTP Request (OAuth2)** | Adds base URL | Use `/admin/api/2025-01/graphql.json` |
| **HTTP Request (Manual)** | Manual | Must hardcode full URL |

---

## Testing the Fixed Workflow

### Step 1: Test "Get Location" Node
1. Click on **"Get Location"** node
2. Click **"Execute Node"**
3. ✅ Expected output:
   ```json
   {
     "id": 67890,
     "name": "My Store",
     "address1": "123 Main St",
     "city": "New York",
     "active": true,
     "admin_graphql_api_id": "gid://shopify/Location/67890"
   }
   ```

### Step 2: Test "Prepare Mutation Data" Node
1. Click on **"Prepare Mutation Data"** node
2. Click **"Execute Node"**
3. ✅ Expected output:
   ```json
   {
     "inventoryItemId": "gid://shopify/InventoryItem/12345678901234567",
     "locationId": "gid://shopify/Location/67890123456789",
     "productId": 8234567890123,
     "merchantSku": "YOUR-SKU",
     "newQuantity": 10
   }
   ```
   **Note**: Both IDs should start with `gid://shopify/`

### Step 3: Test "Update Inventory (GraphQL)" Node
1. Click on **"Update Inventory (GraphQL)"** node
2. Click **"Execute Node"**
3. ✅ Expected success:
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

---

## Common Issues After Fix

### Issue: "Resource not found" at Get Location
**Cause**: No locations in Shopify store
**Fix**: 
1. Go to Shopify Admin → **Settings** → **Locations**
2. Ensure at least one location exists

### Issue: "Invalid GID" in GraphQL mutation
**Cause**: ID format incorrect
**Fix**: Check "Prepare Mutation Data" output - IDs must start with `gid://shopify/`

### Issue: Still getting connection errors
**Cause**: Shopify credential not properly configured
**Fix**:
1. Delete the Shopify OAuth2 credential
2. Create new credential with correct shop domain
3. Format: `your-store.myshopify.com` (no https://)
4. Update all nodes to use new credential

---

## Comparison: HTTP Request URL Formats

### ❌ WRONG - Using Credential Variable
```json
{
  "url": "https://{{$credentials.shopDomain}}/admin/api/2025-01/graphql.json"
}
```
**Error**: Connection cannot be established

### ❌ WRONG - Hardcoded Domain
```json
{
  "url": "https://my-store.myshopify.com/admin/api/2025-01/graphql.json"
}
```
**Problem**: Won't work for different stores, credential not used

### ✅ CORRECT - Relative Path with OAuth2
```json
{
  "url": "/admin/api/2025-01/graphql.json",
  "authentication": "predefinedCredentialType",
  "nodeCredentialType": "shopifyOAuth2Api"
}
```
**Success**: n8n adds base URL automatically

### ✅ BEST - Use Native Shopify Node
```json
{
  "resource": "location",
  "operation": "getAll",
  "type": "n8n-nodes-base.shopify"
}
```
**Success**: No URL configuration needed

---

## Summary of Fix

| Component | Old Approach | New Approach | Result |
|-----------|--------------|--------------|--------|
| **Get Location** | HTTP + GraphQL query | Native Shopify node | ✅ No domain issues |
| **ID Conversion** | Manual string concat | Automatic GID conversion | ✅ Proper format |
| **GraphQL URL** | Full URL with variable | Relative path | ✅ Auto-resolved |

---

## Verification Checklist

Before running the full workflow:

- [ ] Shopify OAuth2 credential configured with correct shop domain
- [ ] "Get Location" node returns location data
- [ ] "Prepare Mutation Data" shows GID format IDs
- [ ] "Update Inventory (GraphQL)" successfully updates stock
- [ ] No connection errors in any node
- [ ] Test with one product before enabling schedule

---

## Related Documentation

- **Full Setup Guide**: `SHOPIFY_INVENTORY_SYNC_SETUP.md`
- **Permissions Fix**: `SHOPIFY_FORBIDDEN_ERROR_FIX.md`
- **Workflow File**: `09-inventory-sync-jtl-to-shopify.json`

---

## Need Help?

If you still see connection errors:
1. **Check credential**: Shop domain format `store.myshopify.com`
2. **Test native node**: Try "Get Location" node first
3. **Verify network**: Ensure n8n can reach Shopify API
4. **Check logs**: Look for detailed error messages in n8n execution logs
