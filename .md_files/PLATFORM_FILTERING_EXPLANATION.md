# 🔍 Platform Filtering in Inventory Sync Workflows

## ❓ The Problem

The inventory sync workflows (`09-inventory-sync-jtl-to-shopify.json` and `10-inventory-sync-jtl-to-woocommerce.json`) were trying to sync **ALL products** from JTL FFN to both Shopify and WooCommerce, regardless of which platform the product originally came from.

**Issue:**
- Shopify workflow was trying to sync WooCommerce products → Errors
- WooCommerce workflow was trying to sync Shopify products → Errors
- Wasted API calls
- Incorrect stock updates

---

## ✅ The Solution

Added **platform filtering** to both workflows to only sync products that match the target platform.

### **How Products Are Identified:**

When products are synced **TO** JTL FFN (from Shopify/WooCommerce), they include an `attributes` array with:

```json
{
  "attributes": [
    {
      "key": "platform",
      "value": "shopify"  // or "woocommerce"
    },
    {
      "key": "externalProductId",
      "value": "12345"
    }
  ]
}
```

### **Filter Logic:**

Both workflows now include a **"Filter [Platform] Products Only"** node that:

1. **Checks `attributes` array** for `platform` key
2. **Compares value** to target platform (`shopify` or `woocommerce`)
3. **Only processes** products that match
4. **Skips** products from other platforms

---

## 🔧 Implementation

### **Shopify Inventory Sync** (`09-inventory-sync-jtl-to-shopify.json`)

**New Node Added:**
- **"Filter Shopify Products Only"** (Code node)
- Position: Between "Split Products" and "Get Shopify Product by SKU"

**Code:**
```javascript
// Filter products by platform - only Shopify products
const product = $input.first().json;

// Check if product has platform attribute
let isShopify = false;

if (product.attributes && Array.isArray(product.attributes)) {
  // Look for platform attribute
  const platformAttr = product.attributes.find(attr => attr.key === 'platform');
  if (platformAttr && platformAttr.value === 'shopify') {
    isShopify = true;
  }
}

// Also check if platform is directly on product (some API responses might have it)
if (!isShopify && product.platform === 'shopify') {
  isShopify = true;
}

if (isShopify) {
  console.log(`Product ${product.merchantSku} is a Shopify product - processing`);
  return [{ json: product }];
} else {
  console.log(`Product ${product.merchantSku} is NOT a Shopify product - skipping`);
  return [];
}
```

---

### **WooCommerce Inventory Sync** (`10-inventory-sync-jtl-to-woocommerce.json`)

**New Node Added:**
- **"Filter WooCommerce Products Only"** (Code node)
- Position: Between "Split Products" and "Get WooCommerce Product by SKU"

**Code:**
```javascript
// Filter products by platform - only WooCommerce products
const product = $input.first().json;

// Check if product has platform attribute
let isWooCommerce = false;

if (product.attributes && Array.isArray(product.attributes)) {
  // Look for platform attribute
  const platformAttr = product.attributes.find(attr => attr.key === 'platform');
  if (platformAttr && platformAttr.value === 'woocommerce') {
    isWooCommerce = true;
  }
}

// Also check if platform is directly on product (some API responses might have it)
if (!isWooCommerce && product.platform === 'woocommerce') {
  isWooCommerce = true;
}

if (isWooCommerce) {
  console.log(`Product ${product.merchantSku} is a WooCommerce product - processing`);
  return [{ json: product }];
} else {
  console.log(`Product ${product.merchantSku} is NOT a WooCommerce product - skipping`);
  return [];
}
```

---

## 📊 Workflow Flow (Updated)

### **Before:**
```
Get Stock from JTL FFN
    ↓
Split Products (ALL products)
    ↓
Get Shopify/WooCommerce Product by SKU (tries ALL products)
    ↓
Update Stock (may fail for wrong platform)
```

### **After:**
```
Get Stock from JTL FFN
    ↓
Split Products (ALL products)
    ↓
Filter [Platform] Products Only (only matching platform)
    ↓
Get Shopify/WooCommerce Product by SKU (only correct platform)
    ↓
Update Stock (only correct platform products)
```

---

## ✅ Benefits

1. **No More Errors**: Only syncs products that exist in the target platform
2. **Efficient**: Skips unnecessary API calls
3. **Accurate**: Stock updates only for correct platform
4. **Logging**: Clear console logs showing which products are processed/skipped

---

## 🔍 How to Verify

### **Check Logs:**

When the workflow runs, you'll see:
- ✅ `Product SKU-123 is a Shopify product - processing`
- ⏭️ `Product SKU-456 is NOT a Shopify product - skipping`

### **Test:**

1. **Create a Shopify product** → Syncs to JTL FFN with `platform: "shopify"`
2. **Create a WooCommerce product** → Syncs to JTL FFN with `platform: "woocommerce"`
3. **Run inventory sync workflows:**
   - Shopify workflow should only process Shopify products
   - WooCommerce workflow should only process WooCommerce products

---

## ⚠️ Important Notes

### **Products Without Platform Attribute:**

If a product doesn't have a `platform` attribute (e.g., manually created in JTL FFN), it will be **skipped** by both workflows.

**Solution:**
- Manually add `platform` attribute in JTL FFN
- Or create products through the sync workflows (they automatically add platform)

### **Multi-Platform Products:**

If a product exists in both Shopify AND WooCommerce:
- It will be synced to JTL FFN **twice** (once from each platform)
- Each will have its own `platform` attribute
- Inventory sync will update both stores separately

This is **correct behavior** - each platform has its own product entry in JTL FFN.

---

## 📝 Summary

**Problem**: Inventory sync workflows were trying to sync all products to all platforms.

**Solution**: Added platform filtering based on `attributes[].platform` value.

**Result**: 
- ✅ Shopify workflow only syncs Shopify products
- ✅ WooCommerce workflow only syncs WooCommerce products
- ✅ No more errors from wrong platform
- ✅ Efficient and accurate sync

