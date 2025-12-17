# 📦 Stock/Inventory Management

## ⚠️ **Important: Manual Inventory Management**

**As per client requirements, inventory/stock is NOT automatically synced from WooCommerce or Shopify to JTL FFN.**

### **Current Behavior:**

1. **Product Sync**: Products are synced from WooCommerce/Shopify to JTL FFN ✅
   - Product information (name, SKU, weight, dimensions, price) is synced
   - **Stock levels are NOT synced** ❌

2. **Manual Inventory Addition**: 
   - Inventory must be manually added in JTL FFN via **"Inbound"** operations
   - This is done through the JTL FFN dashboard or API
   - Client controls when and how much inventory is added

---

## 🔄 **Why Stock Isn't Synced**

### **JTL FFN API Design:**
- Product creation API (`POST /products`) doesn't accept stock as a parameter
- Product update API (`PATCH /products`) doesn't accept stock as a parameter
- Stock must be added via separate **"Inbound"** operations

### **Client Requirement:**
- Client wants full control over inventory management
- Inventory must be manually verified and added
- Prevents automatic stock sync that might not match physical inventory

---

## 📊 **Workflow Behavior**

### **Product Sync Workflows:**

**WooCommerce Product Sync** (`06-woocommerce-products-sync-fixed.json`):
```
WooCommerce Product Updated
    ↓
Transform Product Data (NO stock_quantity)
    ↓
Create/Update Product in JTL FFN
    ↓
Product synced ✅ (Stock = 0 in JTL FFN)
```

**Shopify Product Sync** (`05-shopify-products-sync-FIXED.json`):
```
Shopify Product Updated
    ↓
Transform Product Data (NO inventory_quantity)
    ↓
Create/Update Product in JTL FFN
    ↓
Product synced ✅ (Stock = 0 in JTL FFN)
```

---

## ✅ **How to Add Inventory**

### **Option 1: JTL FFN Dashboard**
1. Log into JTL FFN dashboard
2. Navigate to **Inbound** operations
3. Create a new inbound
4. Add products and quantities
5. Confirm the inbound to make stock available

### **Option 2: JTL FFN API**
Create an inbound via API:
```json
POST /api/v1/merchant/inbounds
{
  "merchantInboundNumber": "INB-SKU-1234567890",
  "warehouseId": "PPBT04DE-76761-0001",
  "items": [
    {
      "inboundItemId": "1",
      "merchantSku": "PRODUCT-SKU",
      "quantity": 10
    }
  ],
  "note": "Manual inventory addition"
}
```

Then confirm the inbound:
```json
PATCH /api/v1/merchant/inbounds/{inboundId}
{
  "status": "Receipted"
}
```

---

## 🔄 **Inventory Sync Direction**

### **Store → JTL FFN (Product Sync):**
- ✅ Products are synced
- ❌ Stock is NOT synced (manual only)

### **JTL FFN → Store (Inventory Sync):**
- ✅ Stock levels ARE synced from JTL FFN to stores
- Workflows: `09-inventory-sync-jtl-to-shopify.json` and `10-inventory-sync-jtl-to-woocommerce.json`
- Runs every 15 minutes
- Updates store inventory based on JTL FFN stock levels

---

## 📝 **Summary**

**Question**: "Why is stock not being synced from stores to JTL FFN?"

**Answer**: 
- Per client requirements, inventory must be manually managed
- Products sync automatically, but stock does not
- Client adds inventory manually via JTL FFN dashboard or API
- Stock levels sync FROM JTL FFN TO stores (not the other way)

**Result**: Client has full control over inventory management! 🎯
