# Quick Setup: Get Your JTL FFN Warehouse ID

## Why You Need This
The WooCommerce → JTL FFN orders workflow **requires** your warehouse ID to create outbound orders. Without it, you'll get a validation error.

---

## Method 1: Using n8n (Recommended - Easiest)

### Step-by-Step:
1. **Open n8n** and create a new workflow (temporary)

2. **Add HTTP Request node** with these settings:
   - **Method:** `GET`
   - **URL:** `https://ffn.api.jtl-software.com/api/v1/merchant/warehouses`
   - **Authentication:** `Predefined Credential Type` → `OAuth2 API`
   - **Credentials:** Select your `JTL oauth Lukas Ehmer` credential

3. **Execute the node** (click "Execute Node")

4. **Copy the warehouse ID** from the response:
```json
{
  "items": [
    {
      "warehouseId": "FULF04XX-12345-0001",  // ← Copy this!
      "fulfillerId": "FULF04XX",
      "name": "Main Warehouse",
      "address": {
        "city": "Hamburg",
        "country": "DE"
      }
    }
  ]
}
```

5. **Paste the warehouseId** into your WooCommerce Orders workflow:
   - Open `03-woocommerce-orders-to-api.json`
   - Find the "Transform Order Data" node
   - Update line ~8:
   ```javascript
   const WAREHOUSE_ID = "FULF04XX-12345-0001"; // ← Replace with your ID
   ```

6. **Delete the temporary workflow**

---

## Method 2: Using cURL (Command Line)

### Prerequisites:
- You need a valid JTL FFN OAuth2 access token
- Can be obtained from n8n by executing a request and checking the headers

### Command:
```bash
curl -X GET "https://ffn.api.jtl-software.com/api/v1/merchant/warehouses" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/json"
```

### Example Response:
```json
{
  "items": [
    {
      "warehouseId": "FULF04XX-12345-0001",
      "fulfillerId": "FULF04XX",
      "name": "Hamburg Warehouse",
      "address": {
        "lastname": "Ehmer",
        "company": "JTL Fulfillment",
        "street": "Industriestrasse 10",
        "city": "Hamburg",
        "zip": "20459",
        "country": "DE",
        "email": "warehouse@jtl-software.de"
      }
    }
  ],
  "totalCount": 1
}
```

Copy the `warehouseId` value.

---

## Method 3: JTL FFN Dashboard (If Available)

1. Log in to your JTL FFN account
2. Navigate to **Warehouses** or **Fulfillment Centers**
3. Find your warehouse
4. Copy the **Warehouse ID** (format: `FULF04XX-XXXXX-XXXX`)

---

## Warehouse ID Format

Valid warehouse IDs follow this pattern:
- **Format:** `FULF04XX-XXXXX-XXXX`
- **Length:** 14-255 characters
- **Example:** `FULF04XX-12345-0001`

Where:
- `FULF` = Fulfiller prefix
- `04XX` = Fulfiller specific identifier
- `12345` = Merchant/Client identifier
- `0001` = Warehouse number (if multiple warehouses)

---

## Multiple Warehouses?

If you have multiple warehouses, you'll see multiple entries in the API response:

```json
{
  "items": [
    {
      "warehouseId": "FULF04XX-12345-0001",
      "name": "Hamburg Warehouse"
    },
    {
      "warehouseId": "FULF04XX-12345-0002",
      "name": "Berlin Warehouse"
    }
  ]
}
```

**Choose the warehouse where you want orders fulfilled.**

### Dynamic Warehouse Selection (Advanced):
If you need to route orders to different warehouses based on conditions (e.g., customer location), you can modify the transformation code:

```javascript
// Example: Route based on shipping country
function selectWarehouse(countryCode) {
  const warehouseMap = {
    'DE': 'FULF04XX-12345-0001', // German warehouse
    'FR': 'FULF04XX-12345-0002', // French warehouse
    'DEFAULT': 'FULF04XX-12345-0001'
  };
  return warehouseMap[countryCode] || warehouseMap['DEFAULT'];
}

const WAREHOUSE_ID = selectWarehouse(shippingAddress.country);
```

---

## Troubleshooting

### Error: "Unauthorized" (401)
**Cause:** OAuth2 credentials expired or invalid
**Fix:** Refresh credentials in n8n OAuth2 settings

### Error: "Warehouse not found" (404)
**Cause:** Warehouse ID doesn't exist or wrong format
**Fix:** Double-check the ID from the API response

### Response is empty (no warehouses)
**Cause:** 
- No warehouses authorized for your account
- Authorization issue with fulfiller

**Fix:** 
1. Contact your JTL FFN account manager
2. Verify your merchant account has warehouse access
3. Check fulfiller authorization status

---

## After Configuration

Once you've updated the `WAREHOUSE_ID` constant:

1. **Save** the workflow
2. **Test** by executing manually
3. **Verify** the order is created in JTL FFN
4. **Enable** the workflow schedule (runs every 5 minutes)

---

## Quick Test

After configuration, test with this n8n expression in the Transform node output:

```javascript
// Add this temporarily at the end of Transform Order Data
console.log('Warehouse ID configured:', WAREHOUSE_ID);
```

You should see your warehouse ID in the execution logs.

---

## Need Help?

If you encounter issues:

1. **Check the error message** in n8n execution logs
2. **Verify credentials** are working (test with products sync)
3. **Review** `WOOCOMMERCE_ORDERS_FIX_SUMMARY.md` for common errors
4. **Test** the warehouse ID with the API endpoint above

---

**Ready?** Get your warehouse ID and update the workflow! 🚀
