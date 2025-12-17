# Quick Reference Card - JTL FFN Integration

## 🚀 Quick Start

### n8n Credential Setup (OAuth2)

```
Name: JTL FFN OAuth2
Type: OAuth2 API
Auth URL: https://oauth2.api.jtl-software.com/authorize
Token URL: https://oauth2.api.jtl-software.com/token
Client ID: a05f35dd-fe00-4e1e-8946-7242477bd3850
Client Secret: [PROVIDED_SEPARATELY]
Scopes: ffn.merchant.read ffn.merchant.write
Allowed Domains: ffn.api.jtl-software.com
```

---

## 📦 Key Configuration Values

```javascript
// In order transformation nodes
const WAREHOUSE_ID = "PPBT04DE-76761-0001";
const SHIPPING_TYPE = "Standard";

// Default values for products
const DEFAULT_WEIGHT = 0.1; // kg
const DEFAULT_DIMENSION = 0.01; // meters
```

---

## 🔗 API Endpoints

### Base URL
```
https://ffn.api.jtl-software.com/api/v1
```

### Products
```bash
GET    /merchant/products              # List all products
GET    /merchant/products?merchantSku=ABC # Get by SKU
POST   /merchant/products              # Create product
PATCH  /merchant/products/{jfsku}      # Update product
```

### Orders (Outbounds)
```bash
GET    /merchant/outbounds             # List orders
POST   /merchant/outbounds             # Create order
GET    /merchant/outbounds/{id}        # Get order details
```

### Warehouses
```bash
GET    /merchant/warehouses            # List warehouses
```

---

## 🔍 Testing Commands

### Get Current User
```bash
curl "https://ffn.api.jtl-software.com/api/v1/users/current" \
  -H "Authorization: Bearer YOUR_TOKEN"
```

### List Products
```bash
curl "https://ffn.api.jtl-software.com/api/v1/merchant/products" \
  -H "Authorization: Bearer YOUR_TOKEN"
```

### Get Product by SKU
```bash
curl "https://ffn.api.jtl-software.com/api/v1/merchant/products?merchantSku=SKU123" \
  -H "Authorization: Bearer YOUR_TOKEN"
```

### List Warehouses
```bash
curl "https://ffn.api.jtl-software.com/api/v1/merchant/warehouses" \
  -H "Authorization: Bearer YOUR_TOKEN"
```

---

## 🛠️ Common Workflows

### Sync a Single Product (WooCommerce)
1. Open `manual-product-sync.json` in n8n
2. Set SKU in the "Get Product by SKU" node
3. Click "Execute Workflow"
4. Check output for success/errors

### Sync a Single Product (Shopify)
1. Open `manual-shopify-product-sync.json` in n8n
2. Set Product ID or SKU in "Get Product" node
3. Click "Execute Workflow"
4. Verify in JTL FFN portal

### Test Order Sync
1. Ensure products exist in JTL FFN first
2. Add inventory to products (JTL FFN portal)
3. Create test order in store
4. Check n8n execution logs
5. Verify outbound in JTL FFN portal

---

## ❌ Common Errors & Quick Fixes

| Error | Meaning | Fix |
|-------|---------|-----|
| `Stocks_NotEnoughStock` | ✅ Working! Just no inventory | Add stock in JTL FFN portal |
| `Products_ProductNotFound` | Product doesn't exist in JTL | Sync product first |
| `Products_DuplicateProduct` | ✅ Product already exists | Expected - skip or update |
| `401 Unauthorized` | Token expired | Re-authenticate OAuth2 in n8n |
| `ValidationError` | Required field missing | Check data transformation code |
| `Domain not allowed` | OAuth2 domain restriction | Add `ffn.api.jtl-software.com` to allowed domains |

---

## 📊 Workflow Status

| Workflow | Trigger | Frequency | Status |
|----------|---------|-----------|--------|
| WooCommerce Products Sync | Webhook | On product update | ✅ |
| WooCommerce Orders Sync | Webhook | On order create | ✅ |
| Shopify Products Sync | Webhook | On product update | ✅ |
| Shopify Orders Sync | Webhook | On order create | ✅ |
| Order Updates (Shopify) | Schedule | Every 10 min | ✅ |
| Order Updates (WooCommerce) | Schedule | Every 10 min | ✅ |
| Inventory Sync | Schedule | Every 15 min | ✅ |
| Admin Dashboard | Webhook | On-demand | ✅ |

---

## 🎯 Integration Flow

```
┌─────────────────┐
│  WooCommerce    │
│    Shopify      │
└────────┬────────┘
         │ Webhook (Product/Order)
         ↓
┌─────────────────┐
│      n8n        │
│  Transformation │
└────────┬────────┘
         │ OAuth2 API Call
         ↓
┌─────────────────┐
│    JTL FFN      │
│  Fulfillment    │
└────────┬────────┘
         │ (Processing)
         ↓
    Fulfillment
```

---

## 🔐 Security Notes

- **Never commit** OAuth2 client secrets
- **Tokens expire** every ~30 minutes (auto-refreshed by n8n)
- **Use HTTPS only** for all API calls
- **Webhook URLs** should be secured with authentication
- **Store credentials** only in n8n credential manager

---

## 📝 Required Product Fields (JTL FFN)

```javascript
{
  "name": "Product Name",           // Required
  "merchantSku": "YOUR-SKU",        // Required
  "identifier": {
    "ean": "1234567890123"          // At least one identifier required
  },
  "weight": 0.5,                    // Required (kg)
  "length": 0.1,                    // Recommended (m)
  "width": 0.1,                     // Recommended (m)
  "height": 0.05,                   // Recommended (m)
  "attributes": [                   // Optional but useful
    {"key": "platform", "value": "woocommerce"}
  ]
}
```

---

## 📝 Required Order Fields (JTL FFN)

```javascript
{
  "merchantOutboundNumber": "12345",  // Required: unique order ID
  "warehouseId": "PPBT04DE-76761-0001", // Required
  "currency": "EUR",                  // Required (ISO 4217)
  "shippingType": "Standard",         // Required
  "shippingAddress": {                // Required
    "street": "Main St 123",
    "city": "Berlin",
    "country": "DE"
  },
  "items": [                          // Required (at least 1)
    {
      "outboundItemId": "item-1",
      "merchantSku": "PRODUCT-SKU",
      "quantity": 1
    }
  ]
}
```

---

## 🎨 Valid Shipping Types

```
- Standard
- Expedited
- NextDay
- SecondDay
- SameDay
- ByShippingLabelProvider
```

---

## 🌐 Portal URLs

| Portal | URL |
|--------|-----|
| **JTL FFN Merchant Portal** | https://fulfillment.jtl-software.com/merchant |
| **OAuth2 Management** | https://oauth2.api.jtl-software.com |
| **API Documentation** | (Refer to JTL_OPENAPI.json) |

---

## 📞 Support Checklist

When asking for help, provide:

1. ✅ Workflow name and node that failed
2. ✅ Full error message from n8n logs
3. ✅ Screenshot of node configuration
4. ✅ Sample data being sent (sanitized)
5. ✅ Expected behavior vs actual behavior
6. ✅ Recent changes made to workflow

---

## ⚡ Performance Tips

1. **Batch operations**: Process multiple items when possible
2. **Filter early**: Use IF nodes to skip unnecessary processing
3. **Error handling**: Use `onError: continueErrorOutput` for resilience
4. **Logging**: Keep detailed logs for troubleshooting
5. **Webhooks**: Faster than polling/scheduled triggers
6. **Credentials**: OAuth2 auto-refreshes tokens

---

## 🎉 Success Indicators

**Product Sync Success:**
- ✅ n8n execution shows "Success" 
- ✅ Product appears in JTL FFN portal
- ✅ `jfsku` returned in response
- ✅ All required fields populated

**Order Sync Success:**
- ✅ n8n execution shows "Success"
- ✅ Outbound appears in JTL FFN portal
- ✅ Status is "Pending" or "Preparation"
- ✅ All line items included

**Order Processing:**
- When JTL FFN has stock, they'll fulfill automatically
- Tracking numbers sync back to stores
- Order status updates automatically

---

*Keep this card handy for quick troubleshooting!*
*Last Updated: November 19, 2025*

