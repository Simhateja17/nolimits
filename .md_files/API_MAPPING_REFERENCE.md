# API Mapping Reference - JTL FFN ↔ Shopify ↔ WooCommerce

This document provides detailed field mappings between Shopify, WooCommerce, and JTL FFN API.

---

## 📋 Table of Contents

- [Orders Mapping](#orders-mapping)
- [Products Mapping](#products-mapping)
- [Inventory Mapping](#inventory-mapping)
- [Customer Data Mapping](#customer-data-mapping)
- [Data Type Conversions](#data-type-conversions)
- [Special Cases](#special-cases)

---

## 📦 Orders Mapping

### Shopify Order → JTL FFN API

| JTL FFN API Field | Shopify Field | Type | Transformation | Required |
|-------------------|---------------|------|----------------|----------|
| `externalOrderId` | `id` | string | `.toString()` | ✅ Yes |
| `orderNumber` | `order_number` | string | Direct | ✅ Yes |
| `orderDate` | `created_at` | ISO 8601 | Direct | ✅ Yes |
| `totalAmount` | `total_price` | float | `parseFloat()` | ✅ Yes |
| `currency` | `currency` | string | Direct (default: "EUR") | ✅ Yes |
| `customerEmail` | `email` | string | Direct | ✅ Yes |
| `customerFirstName` | `customer.first_name` | string | Direct | No |
| `customerLastName` | `customer.last_name` | string | Direct | No |
| `platform` | - | string | Hardcoded: "shopify" | ✅ Yes |
| `status` | `financial_status` | string | Direct | ✅ Yes |

#### Shipping Address Mapping

| JTL FFN API Field | Shopify Field | Transformation |
|-------------------|---------------|----------------|
| `shippingAddress.firstName` | `shipping_address.first_name` | Direct |
| `shippingAddress.lastName` | `shipping_address.last_name` | Direct |
| `shippingAddress.company` | `shipping_address.company` | Direct |
| `shippingAddress.address1` | `shipping_address.address1` | Direct |
| `shippingAddress.address2` | `shipping_address.address2` | Direct |
| `shippingAddress.city` | `shipping_address.city` | Direct |
| `shippingAddress.zip` | `shipping_address.zip` | Direct |
| `shippingAddress.province` | `shipping_address.province` | Direct |
| `shippingAddress.country` | `shipping_address.country_code` | ISO 2-letter code |
| `shippingAddress.phone` | `shipping_address.phone` | Direct |

#### Line Items Mapping

| JTL FFN API Field | Shopify Field | Transformation |
|-------------------|---------------|----------------|
| `items[].productId` | `line_items[].sku` or `line_items[].product_id` | Prefer SKU |
| `items[].quantity` | `line_items[].quantity` | Direct |
| `items[].price` | `line_items[].price` | `parseFloat()` |
| `items[].title` | `line_items[].title` | Direct |
| `items[].sku` | `line_items[].sku` | Direct |
| `items[].variantId` | `line_items[].variant_id` | `.toString()` |

---

### WooCommerce Order → JTL FFN API

| JTL FFN API Field | WooCommerce Field | Type | Transformation | Required |
|-------------------|-------------------|------|----------------|----------|
| `externalOrderId` | `id` | string | `.toString()` | ✅ Yes |
| `orderNumber` | `number` | string | Direct | ✅ Yes |
| `orderDate` | `date_created` | ISO 8601 | Direct | ✅ Yes |
| `totalAmount` | `total` | float | `parseFloat()` | ✅ Yes |
| `currency` | `currency` | string | Direct | ✅ Yes |
| `customerEmail` | `billing.email` | string | Direct | ✅ Yes |
| `customerFirstName` | `billing.first_name` | string | Direct | No |
| `customerLastName` | `billing.last_name` | string | Direct | No |
| `platform` | - | string | Hardcoded: "woocommerce" | ✅ Yes |
| `status` | `status` | string | Direct | ✅ Yes |
| `paymentMethod` | `payment_method` | string | Direct | No |
| `shippingMethod` | `shipping_lines[0].method_title` | string | Direct | No |

#### Shipping Address Mapping

| JTL FFN API Field | WooCommerce Field | Transformation |
|-------------------|-------------------|----------------|
| `shippingAddress.firstName` | `shipping.first_name` | Direct |
| `shippingAddress.lastName` | `shipping.last_name` | Direct |
| `shippingAddress.company` | `shipping.company` | Direct |
| `shippingAddress.address1` | `shipping.address_1` | Direct |
| `shippingAddress.address2` | `shipping.address_2` | Direct |
| `shippingAddress.city` | `shipping.city` | Direct |
| `shippingAddress.zip` | `shipping.postcode` | Direct |
| `shippingAddress.province` | `shipping.state` | Direct |
| `shippingAddress.country` | `shipping.country` | ISO 2-letter code |
| `shippingAddress.phone` | `shipping.phone` or `billing.phone` | Prefer shipping |

#### Line Items Mapping

| JTL FFN API Field | WooCommerce Field | Transformation |
|-------------------|-------------------|----------------|
| `items[].productId` | `line_items[].sku` or `line_items[].product_id` | Prefer SKU |
| `items[].quantity` | `line_items[].quantity` | Direct |
| `items[].price` | `line_items[].price` | `parseFloat()` |
| `items[].title` | `line_items[].name` | Direct |
| `items[].sku` | `line_items[].sku` | Direct |
| `items[].variantId` | `line_items[].variation_id` | `.toString()` |

---

### JTL FFN API → Shopify (Order Updates)

| Shopify Field | JTL FFN API Field | Type | Transformation |
|---------------|-------------------|------|----------------|
| Order ID | `externalOrderId` | string | Direct |
| `fulfillments[].tracking_number` | `trackingNumber` | string | Direct |
| `fulfillments[].tracking_company` | `carrier` | string | Default: "DHL" |
| `fulfillments[].tracking_url` | `trackingUrl` | string | Direct |
| `closed_at` | `completedAt` | ISO 8601 | When status = "completed" |
| `note` | - | string | Generated message |

---

### JTL FFN API → WooCommerce (Order Updates)

| WooCommerce Field | JTL FFN API Field | Type | Transformation |
|-------------------|-------------------|------|----------------|
| Order ID | `externalOrderId` | string | Direct |
| `meta_data[].key` = "tracking_number" | `trackingNumber` | string | Custom meta |
| `meta_data[].key` = "tracking_carrier" | `carrier` | string | Custom meta |
| `meta_data[].key` = "tracking_url" | `trackingUrl` | string | Custom meta |
| `status` | `status` | string | Map to WooCommerce status |
| `customer_note` | - | string | Generated message |

#### Status Mapping

| JTL FFN Status | Shopify Status | WooCommerce Status |
|----------------|----------------|---------------------|
| `pending` | `pending` | `pending` |
| `processing` | `pending` | `processing` |
| `shipped` | `fulfilled` | `completed` |
| `completed` | `fulfilled` + closed | `completed` |
| `cancelled` | `cancelled` | `cancelled` |

---

## 📦 Products Mapping

### Shopify Product → JTL FFN API

| JTL FFN API Field | Shopify Field | Type | Transformation |
|-------------------|---------------|------|----------------|
| `externalProductId` | `id` | string | `.toString()` |
| `title` | `title` | string | Direct |
| `description` | `body_html` | string | HTML allowed |
| `vendor` | `vendor` | string | Direct |
| `productType` | `product_type` | string | Direct |
| `tags` | `tags` | array | Split by comma |
| `status` | `status` | string | Direct |
| `platform` | - | string | Hardcoded: "shopify" |
| `createdAt` | `created_at` | ISO 8601 | Direct |
| `updatedAt` | `updated_at` | ISO 8601 | Direct |

#### Variants Mapping

| JTL FFN API Field | Shopify Field | Transformation |
|-------------------|---------------|----------------|
| `variants[].variantId` | `variants[].id` | `.toString()` |
| `variants[].sku` | `variants[].sku` | Direct |
| `variants[].barcode` | `variants[].barcode` | Direct |
| `variants[].price` | `variants[].price` | `parseFloat()` |
| `variants[].compareAtPrice` | `variants[].compare_at_price` | `parseFloat()` |
| `variants[].weight` | `variants[].weight` | Direct |
| `variants[].weightUnit` | `variants[].weight_unit` | Direct |
| `variants[].inventoryQuantity` | `variants[].inventory_quantity` | Direct |
| `variants[].option1` | `variants[].option1` | Direct (e.g., "Red") |
| `variants[].option2` | `variants[].option2` | Direct (e.g., "Large") |
| `variants[].option3` | `variants[].option3` | Direct |

#### Images Mapping

| JTL FFN API Field | Shopify Field | Transformation |
|-------------------|---------------|----------------|
| `images[].id` | `images[].id` | `.toString()` |
| `images[].src` | `images[].src` | Direct URL |
| `images[].position` | `images[].position` | Direct |
| `images[].alt` | `images[].alt` | Direct |

---

### WooCommerce Product → JTL FFN API

| JTL FFN API Field | WooCommerce Field | Type | Transformation |
|-------------------|-------------------|------|----------------|
| `externalProductId` | `id` | string | `.toString()` |
| `title` | `name` | string | Direct |
| `description` | `description` | string | HTML allowed |
| `shortDescription` | `short_description` | string | HTML allowed |
| `sku` | `sku` | string | Direct |
| `type` | `type` | string | "simple" or "variable" |
| `status` | `status` | string | Direct |
| `featured` | `featured` | boolean | Direct |
| `platform` | - | string | Hardcoded: "woocommerce" |
| `createdAt` | `date_created` | ISO 8601 | Direct |
| `updatedAt` | `date_modified` | ISO 8601 | Direct |

#### Variants/Variations Mapping

| JTL FFN API Field | WooCommerce Field | Transformation |
|-------------------|-------------------|----------------|
| `variants[].variantId` | `variations[]` or `id` | `.toString()` |
| `variants[].sku` | `sku` | Direct |
| `variants[].price` | `price` | `parseFloat()` |
| `variants[].regularPrice` | `regular_price` | `parseFloat()` |
| `variants[].salePrice` | `sale_price` | `parseFloat()` |
| `variants[].weight` | `weight` | Direct |
| `variants[].stockQuantity` | `stock_quantity` | Direct |
| `variants[].stockStatus` | `stock_status` | "instock" or "outofstock" |
| `variants[].manageStock` | `manage_stock` | boolean |

#### Categories Mapping

| JTL FFN API Field | WooCommerce Field | Transformation |
|-------------------|-------------------|----------------|
| `categories[].id` | `categories[].id` | `.toString()` |
| `categories[].name` | `categories[].name` | Direct |
| `categories[].slug` | `categories[].slug` | Direct |

#### Images Mapping

| JTL FFN API Field | WooCommerce Field | Transformation |
|-------------------|-------------------|----------------|
| `images[].id` | `images[].id` | `.toString()` |
| `images[].src` | `images[].src` | Direct URL |
| `images[].position` | `images[].position` | Direct |
| `images[].alt` | `images[].alt` | Direct |
| `images[].name` | `images[].name` | Direct |

---

## 📊 Inventory Mapping

### JTL FFN API → Shopify Inventory

| Shopify Field | JTL FFN API Field | Transformation |
|---------------|-------------------|----------------|
| Product ID | `externalProductId` | Direct |
| Variant ID | `variantId` | Direct |
| `inventory_item_id` | - | Retrieved from product |
| `location_id` | - | Your location ID |
| `available` | `quantity` | Direct |

**Workflow**:
1. Get product by `externalProductId`
2. Find variant by `variantId`
3. Extract `inventory_item_id`
4. Call `inventory_levels/set.json` with quantity

---

### JTL FFN API → WooCommerce Inventory

#### Simple Products

| WooCommerce Field | JTL FFN API Field | Transformation |
|-------------------|-------------------|----------------|
| Product ID | `externalProductId` | Direct |
| `stock_quantity` | `quantity` | Direct |
| `stock_status` | `quantity` | "instock" if > 0, else "outofstock" |
| `manage_stock` | - | Set to `true` |

#### Variable Products

| WooCommerce Field | JTL FFN API Field | Transformation |
|-------------------|-------------------|----------------|
| Product ID | `externalProductId` | Direct |
| Variation ID | `variantId` | Direct |
| `stock_quantity` | `quantity` | Direct |
| `stock_status` | `quantity` | "instock" if > 0, else "outofstock" |
| `manage_stock` | - | Set to `true` |

**API Endpoint**: 
- Simple: `PUT /products/{id}`
- Variable: `PUT /products/{id}/variations/{variation_id}`

---

## 👤 Customer Data Mapping

### Complete Customer Object

#### Shopify Customer

```json
{
  "id": 12345,
  "email": "customer@example.com",
  "first_name": "John",
  "last_name": "Doe",
  "phone": "+1234567890",
  "addresses": [...]
}
```

#### WooCommerce Customer

```json
{
  "id": 67890,
  "email": "customer@example.com",
  "first_name": "John",
  "last_name": "Doe",
  "billing": {...},
  "shipping": {...}
}
```

#### JTL FFN API Customer

```json
{
  "customerEmail": "customer@example.com",
  "customerFirstName": "John",
  "customerLastName": "Doe",
  "shippingAddress": {...},
  "billingAddress": {...}
}
```

---

## 🔄 Data Type Conversions

### String to Number

```javascript
// Shopify/WooCommerce price to JTL FFN
const price = parseFloat(shopifyProduct.price);
```

### Number to String

```javascript
// IDs to string
const externalId = shopifyOrder.id.toString();
```

### Date/Time

```javascript
// ISO 8601 format (all platforms)
const orderDate = new Date().toISOString();
// Output: "2025-11-18T10:30:00.000Z"
```

### Arrays

```javascript
// Shopify tags (comma-separated string) to array
const tags = shopifyProduct.tags.split(',').map(t => t.trim());

// Array to comma-separated string
const tagsString = tags.join(', ');
```

### Boolean to String

```javascript
// WooCommerce featured (boolean) to string
const featured = wooProduct.featured ? "true" : "false";
```

---

## ⚠️ Special Cases

### Case 1: Missing SKU

**Problem**: Product has no SKU

**Solution**:
```javascript
const productId = item.sku || item.product_id.toString();
```

### Case 2: Multiple Addresses

**Problem**: Customer has multiple addresses

**Solution**: Use order-specific shipping address
```javascript
const shippingAddress = order.shipping_address || customer.addresses[0];
```

### Case 3: Variant Without Options

**Problem**: Simple product treated as variant

**Solution**:
```javascript
if (product.type === 'simple') {
  // Create single variant with product ID
  variant.variantId = product.id.toString();
}
```

### Case 4: Currency Conversion

**Problem**: Different currencies

**Solution**:
```javascript
// Store original currency
const currency = order.currency || "EUR";

// Note: JTL FFN may require conversion
// Implement currency conversion if needed
```

### Case 5: Tracking URL Construction

**Shopify Format**:
```javascript
const trackingUrl = `https://www.dhl.com/track?tracking=${trackingNumber}`;
```

**WooCommerce Format**:
```javascript
// Add as custom meta data
meta_data: [
  { key: "tracking_url", value: trackingUrl }
]
```

### Case 6: Order Status Discrepancies

| Platform | Status Values |
|----------|---------------|
| Shopify | pending, authorized, partially_paid, paid, partially_refunded, refunded, voided |
| WooCommerce | pending, processing, on-hold, completed, cancelled, refunded, failed |
| JTL FFN | pending, processing, shipped, completed, cancelled |

**Mapping Logic**:
```javascript
function mapToJTLStatus(platformStatus, platform) {
  const statusMap = {
    shopify: {
      'pending': 'pending',
      'paid': 'processing',
      'fulfilled': 'shipped'
    },
    woocommerce: {
      'pending': 'pending',
      'processing': 'processing',
      'completed': 'shipped'
    }
  };
  
  return statusMap[platform][platformStatus] || 'pending';
}
```

---

## 📋 Validation Rules

### Required Fields

| Entity | Required Fields |
|--------|----------------|
| Order | `externalOrderId`, `orderDate`, `totalAmount`, `currency`, `customerEmail`, `platform` |
| Product | `externalProductId`, `title`, `platform` |
| Inventory | `externalProductId`, `quantity`, `platform` |

### Field Length Limits

| Field | Max Length | Notes |
|-------|------------|-------|
| `title` | 255 chars | Product/Order title |
| `description` | 65535 chars | HTML allowed |
| `sku` | 100 chars | Alphanumeric + dashes |
| `email` | 255 chars | Valid email format |
| `phone` | 20 chars | International format |

### Data Format Validation

```javascript
// Email validation
const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
const isValidEmail = emailRegex.test(email);

// SKU validation (alphanumeric, dashes, underscores)
const skuRegex = /^[A-Za-z0-9_-]+$/;
const isValidSKU = skuRegex.test(sku);

// Phone number (basic validation)
const phoneRegex = /^\+?[1-9]\d{1,14}$/;
const isValidPhone = phoneRegex.test(phone);
```

---

## 🔍 Testing Data Examples

### Test Order (Shopify Format)

```json
{
  "id": 1234567890,
  "order_number": "TEST-001",
  "email": "test@example.com",
  "created_at": "2025-11-18T10:00:00Z",
  "total_price": "99.99",
  "currency": "USD",
  "customer": {
    "first_name": "John",
    "last_name": "Doe"
  },
  "shipping_address": {
    "address1": "123 Test St",
    "city": "Test City",
    "zip": "12345",
    "country_code": "US"
  },
  "line_items": [
    {
      "product_id": 111,
      "variant_id": 222,
      "sku": "TEST-SKU-001",
      "title": "Test Product",
      "quantity": 2,
      "price": "49.99"
    }
  ]
}
```

### Test Product (WooCommerce Format)

```json
{
  "id": 999,
  "name": "Test Variable Product",
  "type": "variable",
  "sku": "VAR-PROD-001",
  "regular_price": "79.99",
  "stock_quantity": 50,
  "manage_stock": true,
  "variations": [888, 889],
  "categories": [
    { "id": 10, "name": "Electronics" }
  ],
  "images": [
    {
      "id": 1,
      "src": "https://example.com/image.jpg"
    }
  ]
}
```

---

## 📚 Additional Resources

### API Documentation Links

- **JTL FFN API**: https://ffn-sbx.api.jtl-software.com/api-docs/
- **Shopify Admin API**: https://shopify.dev/docs/api/admin-rest
- **WooCommerce REST API**: https://woocommerce.github.io/woocommerce-rest-api-docs/

### N8N Node Documentation

- **Shopify Node**: https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.shopify/
- **WooCommerce Node**: https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.woocommerce/
- **HTTP Request Node**: https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.httprequest/

---

**Last Updated**: 2025-11-18  
**Version**: 1.0.0

