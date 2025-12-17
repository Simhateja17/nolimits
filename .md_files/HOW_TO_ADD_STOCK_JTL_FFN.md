# 📦 How to Increase Stock for a Product in JTL FFN

## Overview

To add stock to a product in JTL FFN, you need to create an **"Inbound"** operation. This is the only way to increase inventory levels in JTL FFN.

---

## 🎯 Method 1: JTL FFN Dashboard (Easiest)

### Step-by-Step:

1. **Log into JTL FFN Dashboard**
   - Go to your JTL FFN account
   - Navigate to the dashboard

2. **Go to Inbound Operations**
   - Look for **"Inbound"** or **"Inbound Operations"** in the menu
   - Click to open the inbound management section

3. **Create New Inbound**
   - Click **"Create New Inbound"** or **"Add Inbound"** button
   - Fill in the required fields:
     - **Inbound Number**: A unique identifier (e.g., `INB-2025-001`)
     - **Warehouse**: Select your warehouse
     - **Date**: Today's date

4. **Add Products**
   - Click **"Add Item"** or **"Add Product"**
   - Search for your product by:
     - **SKU** (merchantSku) - e.g., `SKU123457023`
     - Or **JTL SKU** (jfsku) - e.g., `V64401Q2GMG`
   - Enter the **quantity** you want to add (e.g., `20`)
   - Repeat for additional products if needed

5. **Save and Confirm**
   - Review the inbound details
   - Click **"Save"** or **"Create"**
   - **Important**: The stock will be in **"Awaiting delivery"** status initially

6. **Confirm the Inbound (Make Stock Available)**
   - Find your newly created inbound
   - Change status to **"Receipted"** or **"Confirmed"**
   - This makes the stock immediately available for orders

---

## 🔧 Method 2: JTL FFN API (Programmatic)

### Prerequisites:
- Valid JTL FFN OAuth2 access token
- Your `warehouseId` (see below on how to get it)
- Product `merchantSku` or `jfsku`

### Step 1: Get Your Warehouse ID

**Using n8n:**
1. Create a temporary HTTP Request node
2. Method: `GET`
3. URL: `https://ffn.api.jtl-software.com/api/v1/merchant/warehouses`
4. Authentication: Use your JTL OAuth2 credentials
5. Execute → Copy the `warehouseId` from response

**Example Response:**
```json
{
  "items": [
    {
      "warehouseId": "FULF04XX-12345-0001",  // ← Copy this!
      "name": "Main Warehouse"
    }
  ]
}
```

### Step 2: Create Inbound via API

**Endpoint:**
```
POST https://ffn.api.jtl-software.com/api/v1/merchant/inbounds
```

**Request Body:**
```json
{
  "merchantInboundNumber": "INB-2025-001",
  "warehouseId": "FULF04XX-12345-0001",
  "items": [
    {
      "inboundItemId": "1",
      "merchantSku": "SKU123457023",
      "quantity": 20
    }
  ],
  "note": "Manual inventory addition - Product SKU123457023"
}
```

**Required Fields:**
- `merchantInboundNumber`: Unique identifier for this inbound (max 255 chars)
- `warehouseId`: Your warehouse ID (14-255 chars, format: `FULF04XX-XXXXX-XXXX`)
- `items`: Array of products to add
  - `inboundItemId`: Unique ID for this item in the inbound (e.g., `"1"`, `"2"`)
  - `merchantSku` OR `jfsku`: Product identifier (use one or the other)
  - `quantity`: Number of units to add (decimal allowed)

**Optional Fields:**
- `note`: Description/notes for this inbound
- `purchaseOrderNumber`: PO number if applicable
- `externalInboundNumber`: External reference number

**Example Response (201 Created):**
```json
{
  "inboundId": "MERC03INBND01",
  "merchantInboundNumber": "INB-2025-001",
  "status": "Announced",
  "warehouseId": "FULF04XX-12345-0001",
  "items": [
    {
      "inboundItemId": "1",
      "merchantSku": "SKU123457023",
      "quantity": 20
    }
  ]
}
```

**Save the `inboundId`** - you'll need it for Step 3!

### Step 3: Confirm Inbound (Make Stock Available)

After creating the inbound, the stock is in **"Announced"** status (awaiting delivery). To make it immediately available:

**Endpoint:**
```
PATCH https://ffn.api.jtl-software.com/api/v1/merchant/inbounds/{inboundId}
```

**Request Body:**
```json
{
  "status": "Receipted"
}
```

**Replace `{inboundId}`** with the ID from Step 2 (e.g., `MERC03INBND01`)

**Example Response (200 OK):**
```json
{
  "inboundId": "MERC03INBND01",
  "status": "Receipted",
  "warehouseId": "FULF04XX-12345-0001",
  "items": [
    {
      "merchantSku": "SKU123457023",
      "quantity": 20,
      "status": "Receipted"
    }
  ]
}
```

✅ **Stock is now available!** The product will show the new stock level in JTL FFN.

---

## 📋 Complete API Example (cURL)

```bash
# Step 1: Create Inbound
curl -X POST "https://ffn.api.jtl-software.com/api/v1/merchant/inbounds" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "merchantInboundNumber": "INB-2025-001",
    "warehouseId": "FULF04XX-12345-0001",
    "items": [
      {
        "inboundItemId": "1",
        "merchantSku": "SKU123457023",
        "quantity": 20
      }
    ],
    "note": "Adding 20 units of SKU123457023"
  }'

# Response will include inboundId, e.g., "MERC03INBND01"

# Step 2: Confirm Inbound
curl -X PATCH "https://ffn.api.jtl-software.com/api/v1/merchant/inbounds/MERC03INBND01" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "status": "Receipted"
  }'
```

---

## 🎯 Using merchantSku vs jfsku

**You can use EITHER field in the `items` array:**

### Option A: Using merchantSku (Recommended)
```json
{
  "inboundItemId": "1",
  "merchantSku": "SKU123457023",  // ← Your WooCommerce/Shopify SKU
  "quantity": 20
}
```

### Option B: Using jfsku
```json
{
  "inboundItemId": "1",
  "jfsku": "V64401Q2GMG",  // ← JTL FFN's internal SKU
  "quantity": 20
}
```

**Recommendation:** Use `merchantSku` because:
- It's the SKU from your store (WooCommerce/Shopify)
- It's easier to identify products
- It matches what you see in your store

---

## ⚠️ Important Notes

1. **Stock Status Flow:**
   - `Announced` → Stock is added but not yet available
   - `Receipted` → Stock is available for orders ✅

2. **You MUST confirm the inbound** to make stock available. Just creating it isn't enough!

3. **Multiple Products:**
   - Add multiple items to the `items` array:
   ```json
   "items": [
     {
       "inboundItemId": "1",
       "merchantSku": "SKU123457023",
       "quantity": 20
     },
     {
       "inboundItemId": "2",
       "merchantSku": "SKU238952",
       "quantity": 15
     }
   ]
   ```

4. **inboundItemId Format:**
   - Must be unique within the inbound
   - Can be any string (e.g., `"1"`, `"2"`, `"item-1"`)
   - Typically just use sequential numbers: `"1"`, `"2"`, `"3"`

5. **After Adding Stock:**
   - Stock will sync to WooCommerce/Shopify automatically via the inventory sync workflows
   - Sync runs every 15 minutes
   - Or you can trigger it manually in n8n

---

## 🔍 Troubleshooting

### Error: "WarehouseId field required"
- Make sure you've included `warehouseId` in the request
- Verify the warehouse ID is correct (get it from `/api/v1/merchant/warehouses`)

### Error: "The InboundItemId field is required"
- Make sure each item in the `items` array has an `inboundItemId` field
- Use simple values like `"1"`, `"2"`, etc.

### Error: "Product 'SKU123' not found"
- Verify the product exists in JTL FFN
- Check if you're using the correct `merchantSku` or `jfsku`
- Products must be synced to JTL FFN before you can add stock

### Stock Not Showing Up
- Make sure you've confirmed the inbound (status = "Receipted")
- Check the product in JTL FFN dashboard
- Wait a few minutes for the system to update

---

## 📚 Related Documentation

- **Stock Sync Explanation**: `STOCK_SYNC_EXPLANATION.md`
- **Get Warehouse ID**: `GET_WAREHOUSE_ID_GUIDE.md`
- **JTL FFN API Docs**: `JTL_OPENAPI.json`

---

## ✅ Quick Checklist

- [ ] Get your `warehouseId` from `/api/v1/merchant/warehouses`
- [ ] Know your product's `merchantSku` (from WooCommerce/Shopify)
- [ ] Create inbound with `POST /api/v1/merchant/inbounds`
- [ ] Save the `inboundId` from the response
- [ ] Confirm inbound with `PATCH /api/v1/merchant/inbounds/{inboundId}` (status: "Receipted")
- [ ] Verify stock appears in JTL FFN dashboard
- [ ] Wait for inventory sync to update WooCommerce/Shopify (or trigger manually)

---

**Need Help?** Check the console logs in n8n workflows or JTL FFN API error responses for detailed error messages.

