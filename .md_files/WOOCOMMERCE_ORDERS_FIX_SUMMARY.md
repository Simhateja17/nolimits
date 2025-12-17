# WooCommerce Orders → JTL FFN Outbound Sync - Fix Summary

## Issue Resolved
Fixed the WooCommerce orders sync workflow (`03-woocommerce-orders-to-api.json`) to properly create JTL FFN outbound orders according to the API schema requirements.

---

## Changes Made

### 1. **Complete Schema Alignment**
The transformation code now correctly maps WooCommerce orders to JTL FFN's `CreateOutboundRequest` schema:

#### Required Fields (Fixed):
- ✅ `merchantOutboundNumber` - Uses WooCommerce order ID
- ✅ `warehouseId` - **REQUIRES CONFIGURATION** (see below)
- ✅ `currency` - ISO 4217 3-letter currency code
- ✅ `shippingAddress` - Proper address structure with required fields
- ✅ `items[]` - Array of outbound items with correct structure

### 2. **Address Structure Fixed**
**Before:** Used incorrect field names (`address1`, `address2`, etc.)
**After:** Uses JTL FFN schema-compliant names:
```javascript
{
  "firstname": "...",
  "lastname": "...",
  "street": "...",          // ✅ Changed from address1 (REQUIRED)
  "extraAddressLine": "...", // ✅ Changed from address2
  "city": "...",            // ✅ REQUIRED
  "country": "DE",          // ✅ REQUIRED (ISO 3166 alpha-2)
  "zip": "...",
  "email": "...",
  "phone": "..."
}
```

### 3. **Items Structure Fixed**
**Before:** Used incorrect field names (`productId`, `title`, `variantId`)
**After:** Uses JTL FFN outbound item schema:
```javascript
{
  "outboundItemId": "123",    // ✅ REQUIRED (unique per item)
  "merchantSku": "SKU-001",   // ✅ Either this OR jfsku required
  "quantity": 2,              // ✅ REQUIRED
  "name": "Product Name",     // ✅ Optional
  "price": 15.99,            // ✅ Optional (for insurance/customs)
  "vat": 3.04                // ✅ Optional
}
```

### 4. **Status Mapping Corrected**
**Critical Change:** For NEW outbound creation, only `Preparation` or `Pending` statuses are allowed.

**Before:**
```javascript
'processing': 'Acknowledged',  // ❌ NOT allowed for new outbounds
'completed': 'Shipped',        // ❌ NOT allowed for new outbounds
'cancelled': 'Canceled'        // ❌ NOT allowed for new outbounds
```

**After:**
```javascript
'processing': 'Pending',   // ✅ Valid for new outbounds
'completed': 'Pending',    // ✅ Fulfiller will update status later
'cancelled': 'Pending'     // ✅ Can be canceled after creation
```

All WooCommerce order statuses now map to `Pending` status for new outbound creation. The fulfiller will update the status as the order progresses through their system.

### 5. **Additional Improvements**
- ✅ Added `externalNumber` field for WooCommerce order number tracking
- ✅ Added `orderValue` field for total order value
- ✅ Added `shippingFee` field for shipping costs
- ✅ Added `salesChannel` field set to "WooCommerce"
- ✅ Added `internalNote` with payment and shipping method details
- ✅ Added `externalNote` for customer notes (visible on package)
- ✅ Updated logging to use correct field names

---

## ⚠️ REQUIRED CONFIGURATION

### **Warehouse ID Setup**
You **MUST** configure your JTL FFN warehouse ID before the workflow will work:

**Location:** Line ~8 in the "Transform Order Data" Code node
```javascript
const WAREHOUSE_ID = "FULF04XX-12345-0001"; // TODO: Replace with your actual warehouse ID
```

**How to get your Warehouse ID:**

#### Option 1: From JTL FFN Dashboard
1. Log in to your JTL FFN account
2. Navigate to Warehouses section
3. Copy your warehouse ID (format: `FULF04XX-XXXXX-XXXX`)

#### Option 2: Via API Call
```bash
curl -X GET "https://ffn.api.jtl-software.com/api/v1/merchant/warehouses" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

#### Option 3: Use n8n HTTP Request Node
1. Add a temporary HTTP Request node
2. Method: GET
3. URL: `https://ffn.api.jtl-software.com/api/v1/merchant/warehouses`
4. Authentication: Use your JTL OAuth2 credentials
5. Execute to see your warehouse IDs
6. Copy the `warehouseId` value
7. Delete the temporary node

**Example warehouse IDs:**
- `FULF04XX-12345-0001` (German warehouse)
- `FULF04XX-67890-0002` (Second warehouse)

---

## Testing Checklist

### Before Testing:
- [ ] Update `WAREHOUSE_ID` constant in Transform Order Data node
- [ ] Verify JTL FFN OAuth2 credentials are configured
- [ ] Verify WooCommerce API credentials are configured
- [ ] Check that you have at least one product in both WooCommerce and JTL FFN with matching SKUs

### Test Workflow:
1. **Manual Execution**
   - Open workflow in n8n
   - Click "Execute Workflow"
   - Verify it fetches WooCommerce orders
   - Check transformation output matches schema
   - Verify API call succeeds (201 Created)

2. **Expected API Response (Success - 201 Created)**
```json
{
  "outboundId": "MERC02XXXX",
  "merchantOutboundNumber": "12345",
  "status": "Pending",
  "warehouseId": "FULF04XX-12345-0001",
  "items": [...],
  "shippingAddress": {...}
}
```

3. **Common Validation Errors to Check:**
   - ❌ `WarehouseId` required → Update WAREHOUSE_ID constant
   - ❌ `ShippingAddress.Street` required → Check WooCommerce has address data
   - ❌ `Items[].OutboundItemId` required → Verify line_items have IDs
   - ❌ `Items[].Jfsku or MerchantSku` required → Check product SKUs exist
   - ❌ Status validation → Should now be resolved (all map to Pending)

---

## API Schema Reference

### CreateOutboundRequest (Required Fields)
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `merchantOutboundNumber` | string | ✅ | Unique order identifier (max 255 chars) |
| `warehouseId` | string | ✅ | Target warehouse ID (14-255 chars) |
| `currency` | string | ✅ | ISO 4217 currency code (3 chars: EUR, USD, etc.) |
| `shippingAddress` | object | ✅ | Delivery address (see below) |
| `items` | array | ✅ | At least 1 outbound item (see below) |

### CreateAddressRequest (Required Fields)
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `street` | string | ✅ | Street address |
| `city` | string | ✅ | City name |
| `country` | string | ✅ | ISO 3166 alpha-2 code (2 chars: DE, US, etc.) |

### CreateOutboundItemRequest (Required Fields)
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `outboundItemId` | string | ✅ | Unique item identifier within order |
| `quantity` | number | ✅ | Item quantity (decimal allowed) |
| `jfsku` OR `merchantSku` | string | ✅ | Product identifier (11 chars for jfsku) |

---

## Additional Notes

### Status Workflow
The correct status flow for outbound orders in JTL FFN:

1. **Merchant creates** → `Pending` or `Preparation`
2. **Fulfiller acknowledges** → `Acknowledged`
3. **Fulfiller locks for picking** → `Locked`
4. **Fulfiller picks order** → `Pickprocess`
5. **Fulfiller ships** → `Shipped` or `PartiallyShipped`
6. **Can be canceled** → `Canceled` or `PartiallyCanceled`

Your workflow now correctly creates orders in `Pending` status, allowing the fulfiller to progress through their workflow.

### Field Mapping Summary
| WooCommerce Field | JTL FFN Field | Notes |
|-------------------|---------------|-------|
| `order.id` | `merchantOutboundNumber` | Unique order ID |
| `order.number` | `externalNumber` | Order number displayed to customer |
| `line_items[].id` | `items[].outboundItemId` | Line item ID |
| `line_items[].sku` | `items[].merchantSku` | Product SKU |
| `shipping.address_1` | `shippingAddress.street` | Primary address line |
| `shipping.address_2` | `shippingAddress.extraAddressLine` | Secondary address line |
| `order.currency` | `currency` | Converted to uppercase |
| `order.total` | `orderValue` | Total order amount |

---

## Support & Documentation

### JTL FFN API Documentation
- OpenAPI Spec: `JTL_OPENAPI.json` (in project root)
- API Base URL: `https://ffn.api.jtl-software.com/api/v1/merchant/`
- Endpoint: `POST /outbounds`

### Workflow Files
- Updated workflow: `n8n-workflows/03-woocommerce-orders-to-api.json`
- Products workflow: `n8n-workflows/06-woocommerce-products-sync.json`

### Related Documentation
- `API_MAPPING_REFERENCE.md` - Complete API field mappings
- `TESTING_GUIDE.md` - Testing procedures
- `CLIENT_QUESTIONS_AND_ANSWERS.txt` - Common issues resolved

---

## Summary

✅ **Fixed all 8 validation errors**:
1. Status → Now uses `Pending` for new outbounds
2. WarehouseId → Added with configuration constant
3. MerchantOutboundNumber → Uses WooCommerce order ID
4. ShippingAddress.Street → Changed from address1
5. Items[].OutboundItemId → Uses line item ID
6. Items[].Jfsku/MerchantSku → Uses product SKU
7. Currency → Properly formatted (3-char uppercase)
8. Items array → Correctly structured with required fields

**Next Step:** Configure `WAREHOUSE_ID` in the transformation code and test!
