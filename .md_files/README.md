# N8N E-commerce Integration: Shopify & WooCommerce ↔ JTL FFN API

This repository contains comprehensive N8N workflows to automate data synchronization between Shopify/WooCommerce stores and the JTL Fulfillment Network (FFN) API.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Workflow Architecture](#workflow-architecture)
- [Prerequisites](#prerequisites)
- [Installation & Setup](#installation--setup)
- [Workflow Descriptions](#workflow-descriptions)
- [Configuration Guide](#configuration-guide)
- [Testing](#testing)
- [Troubleshooting](#troubleshooting)
- [Maintenance](#maintenance)

---

## 🎯 Overview

This integration automates the complete data flow between e-commerce platforms and JTL FFN API:

- **Orders**: Bidirectional sync of orders, tracking numbers, and order status
- **Products**: Sync product catalogs including variants and images
- **Inventory**: Real-time inventory synchronization

### Supported Platforms

- ✅ Shopify
- ✅ WooCommerce
- ✅ JTL FFN Merchant API (Sandbox & Production)

---

## ✨ Features

### Order Management
- ✅ Automatic order retrieval from stores
- ✅ Order creation in JTL FFN API
- ✅ Tracking number updates back to stores
- ✅ Automatic order completion/closure
- ✅ Customer notifications

### Product Synchronization
- ✅ Product creation and updates
- ✅ Variant management (sizes, colors, etc.)
- ✅ Image synchronization
- ✅ Category and tag mapping
- ✅ Duplicate detection

### Inventory Management
- ✅ Real-time stock level updates
- ✅ Multi-location support (Shopify)
- ✅ Simple and variable product support (WooCommerce)
- ✅ Automatic stock status updates

### Error Handling & Logging
- ✅ Comprehensive error handling
- ✅ Automatic retry logic
- ✅ Detailed logging for debugging
- ✅ Failed operation tracking

---

## 🏗️ Workflow Architecture

### Week 1: Orders Workflow (Days 1-5)

```
┌─────────────────┐      ┌──────────────┐      ┌─────────────┐
│  Shopify/WooC   │ ───> │ Transform    │ ───> │  JTL FFN    │
│  New Orders     │      │ Order Data   │      │  API        │
└─────────────────┘      └──────────────┘      └─────────────┘
                                                       │
                                                       ▼
┌─────────────────┐      ┌──────────────┐      ┌─────────────┐
│  Store Update   │ <─── │ Add Tracking │ <─── │  Get Order  │
│  Close Order    │      │ & Status     │      │  Updates    │
└─────────────────┘      └──────────────┘      └─────────────┘
```

### Week 2: Products & Inventory (Days 6-14)

```
┌─────────────────┐      ┌──────────────┐      ┌─────────────┐
│  Store Products │ ───> │ Transform    │ ───> │  JTL FFN    │
│  & Variants     │      │ Product Data │      │  API        │
└─────────────────┘      └──────────────┘      └─────────────┘
                                                       │
                                                       ▼
┌─────────────────┐      ┌──────────────┐      ┌─────────────┐
│  Update Store   │ <─── │ Transform    │ <─── │  Inventory  │
│  Inventory      │      │ Stock Data   │      │  Updates    │
└─────────────────┘      └──────────────┘      └─────────────┘
```

---

## 📦 Prerequisites

### Required Software
- **N8N** v1.0.0 or higher (self-hosted or cloud)
- **Node.js** v18.x or higher (for self-hosted N8N)
- **Database** (PostgreSQL recommended for production)

### API Access & Credentials

#### 1. JTL FFN API
- Merchant API credentials
- Base URL: `https://ffn-sbx.api.jtl-software.com` (sandbox)
- Base URL: `https://ffn.api.jtl-software.com` (production)
- Authentication: Bearer token or API key

#### 2. Shopify
- Shopify Partner account or store access
- Admin API access token
- Required permissions:
  - `read_products`, `write_products`
  - `read_orders`, `write_orders`
  - `read_inventory`, `write_inventory`
  - `read_fulfillments`, `write_fulfillments`

#### 3. WooCommerce
- WordPress site with WooCommerce installed
- REST API access enabled
- Consumer Key and Consumer Secret
- Required permissions: Read/Write for products, orders, and stock

---

## 🚀 Installation & Setup

### Step 1: Clone or Download Workflows

```bash
# Download all workflow JSON files
git clone <repository-url>
cd n8n-workflows
```

### Step 2: Import Workflows into N8N

1. Open your N8N instance
2. Go to **Workflows** → **Import from File**
3. Import each JSON file in order:
   - `01-shopify-orders-to-api.json`
   - `02-api-to-shopify-order-updates.json`
   - `03-woocommerce-orders-to-api.json`
   - `04-api-to-woocommerce-order-updates.json`
   - `05-shopify-products-sync.json`
   - `06-woocommerce-products-sync.json`
   - `07-inventory-sync-api-to-stores.json`

### Step 3: Configure Credentials

#### JTL FFN API Credentials

1. In N8N, go to **Credentials** → **New**
2. Select **HTTP Header Auth**
3. Configure:
   - **Name**: `JTL FFN API Auth`
   - **Header Name**: `Authorization`
   - **Header Value**: `Bearer YOUR_API_TOKEN`

#### Shopify Credentials

1. Go to **Credentials** → **New**
2. Select **Shopify API**
3. Configure:
   - **Access Token**: Your Shopify access token
   - **Shop Subdomain**: `your-store.myshopify.com`
   - **API Version**: `2024-01` (or latest)

#### WooCommerce Credentials

1. Go to **Credentials** → **New**
2. Select **WooCommerce API**
3. Configure:
   - **Consumer Key**: Your WooCommerce consumer key
   - **Consumer Secret**: Your WooCommerce consumer secret
   - **WooCommerce URL**: `https://your-store.com`

### Step 4: Update Workflow Nodes

Open each workflow and update the following placeholders:

#### In All Workflows:
- Replace `SHOPIFY_CREDENTIAL_ID` with your Shopify credential name
- Replace `WOOCOMMERCE_CREDENTIAL_ID` with your WooCommerce credential name
- Replace `JTL_FFN_API_CREDENTIAL_ID` with your JTL FFN credential name

#### In Inventory Sync Workflow:
- Replace `YOUR_DEFAULT_LOCATION_ID` with your Shopify location ID
- Update `{{$json["shopifyStoreDomain"]}}` and `{{$json["woocommerceUrl"]}}` variables

### Step 5: Test Each Workflow

1. **Test Mode**: Use the "Execute Workflow" button in N8N
2. **Check Logs**: Review execution logs for each node
3. **Verify Data**: Confirm data appears correctly in stores and API

---

## 📚 Workflow Descriptions

### 1. Shopify Orders → JTL FFN API
**File**: `01-shopify-orders-to-api.json`

- **Trigger**: Schedule (every 5 minutes)
- **Function**: Fetches new/updated orders from Shopify and sends them to JTL FFN API
- **Data Mapping**:
  - Order details (ID, number, date, total)
  - Customer information
  - Shipping & billing addresses
  - Line items with SKUs and quantities

### 2. JTL FFN API → Shopify Order Updates
**File**: `02-api-to-shopify-order-updates.json`

- **Trigger**: Schedule (every 10 minutes)
- **Function**: Fetches order updates from API and updates Shopify
- **Updates**:
  - Tracking numbers and carriers
  - Fulfillment status
  - Order completion/closure

### 3. WooCommerce Orders → JTL FFN API
**File**: `03-woocommerce-orders-to-api.json`

- **Trigger**: Schedule (every 5 minutes)
- **Function**: Fetches orders from WooCommerce and syncs to API
- **Features**: Similar to Shopify workflow with WooCommerce-specific data structure

### 4. JTL FFN API → WooCommerce Order Updates
**File**: `04-api-to-woocommerce-order-updates.json`

- **Trigger**: Schedule (every 10 minutes)
- **Function**: Updates WooCommerce orders with tracking and status
- **Features**:
  - Customer notes with tracking info
  - Order status updates
  - Completion automation

### 5. Shopify Products Sync
**File**: `05-shopify-products-sync.json`

- **Trigger**: Schedule (every 1 hour)
- **Function**: Syncs products from Shopify to JTL FFN API
- **Handles**:
  - Product variants (size, color, etc.)
  - Product images
  - Pricing and SKUs
  - Inventory quantities

### 6. WooCommerce Products Sync
**File**: `06-woocommerce-products-sync.json`

- **Trigger**: Schedule (every 1 hour)
- **Function**: Syncs products from WooCommerce to API
- **Supports**:
  - Simple products
  - Variable products
  - Product variations
  - Categories and attributes

### 7. Inventory Sync (API → Stores)
**File**: `07-inventory-sync-api-to-stores.json`

- **Trigger**: Schedule (every 15 minutes)
- **Function**: Updates inventory in both Shopify and WooCommerce from API
- **Features**:
  - Real-time stock updates
  - Platform-specific handling
  - Variant inventory management
  - Automatic stock status updates

---

## ⚙️ Configuration Guide

### Customizing Sync Intervals

Edit the schedule trigger in each workflow:

```json
{
  "parameters": {
    "rule": {
      "interval": [
        {
          "field": "minutes",
          "minutesInterval": 5  // Change this value
        }
      ]
    }
  }
}
```

**Recommended Intervals**:
- Orders: 5-10 minutes
- Order Updates: 10-15 minutes
- Products: 1-4 hours
- Inventory: 15-30 minutes

### Adjusting Batch Sizes

In "Get Orders" or "Get Products" nodes:

```json
{
  "parameters": {
    "limit": 50  // Adjust batch size
  }
}
```

**Performance Tips**:
- Smaller batches (25-50): Faster execution, more API calls
- Larger batches (100-250): Fewer API calls, longer execution

### Error Handling Configuration

Each workflow includes error handling nodes. Customize error behavior:

```javascript
// In Error Handler node
const errorLog = {
  "timestamp": new Date().toISOString(),
  "orderId": orderId,
  "error": error
};

// Add alerting (optional)
// Send to Slack, email, or webhook
```

### Adding Slack Notifications

Add a Slack node after error handlers:

1. Add **Slack** node
2. Connect from **Error Handler**
3. Configure message template:

```
⚠️ Sync Error Detected
Order/Product ID: {{$json["orderId"]}}
Platform: {{$json["platform"]}}
Error: {{$json["error"]}}
Time: {{$json["timestamp"]}}
```

---

## 🧪 Testing

### Test Environment Setup

1. **Create Test Stores**:
   - Shopify: Use Shopify Partner development store
   - WooCommerce: Use local WordPress installation or staging site

2. **Use JTL FFN Sandbox API**:
   - URL: `https://ffn-sbx.api.jtl-software.com`
   - Obtain sandbox credentials from JTL

### Testing Checklist

#### Orders Testing
- [ ] Create test order in Shopify
- [ ] Verify order appears in JTL FFN API
- [ ] Add tracking number in API
- [ ] Verify tracking updates in Shopify
- [ ] Mark order complete in API
- [ ] Verify order closes in Shopify
- [ ] Repeat for WooCommerce

#### Products Testing
- [ ] Create product with variants in Shopify
- [ ] Verify product sync to API
- [ ] Update product in Shopify
- [ ] Verify update in API
- [ ] Repeat for WooCommerce

#### Inventory Testing
- [ ] Update stock in JTL FFN API
- [ ] Verify inventory updates in Shopify
- [ ] Verify inventory updates in WooCommerce
- [ ] Test with product variants
- [ ] Test out-of-stock scenarios

### Test Report Template

```markdown
## Test Report - [Date]

### Environment
- N8N Version: 
- Shopify Store: 
- WooCommerce Store: 
- JTL FFN API: Sandbox/Production

### Test Results

#### Orders Workflow
| Test Case | Shopify | WooCommerce | Status |
|-----------|---------|-------------|--------|
| New Order Sync | ✅ | ✅ | Pass |
| Tracking Update | ✅ | ✅ | Pass |
| Order Completion | ✅ | ✅ | Pass |

#### Products Workflow
| Test Case | Shopify | WooCommerce | Status |
|-----------|---------|-------------|--------|
| Product Creation | ✅ | ✅ | Pass |
| Product Update | ✅ | ✅ | Pass |
| Variant Sync | ✅ | ✅ | Pass |

#### Inventory Workflow
| Test Case | Shopify | WooCommerce | Status |
|-----------|---------|-------------|--------|
| Stock Update | ✅ | ✅ | Pass |
| Variant Stock | ✅ | ✅ | Pass |
| Out of Stock | ✅ | ✅ | Pass |

### Issues Identified
[List any issues found during testing]

### Recommendations
[Any improvements or optimizations needed]
```

---

## 🔧 Troubleshooting

### Common Issues

#### 1. Authentication Errors

**Symptom**: 401 Unauthorized or 403 Forbidden errors

**Solutions**:
- Verify API credentials are correct
- Check token expiration dates
- Ensure proper permissions are granted
- For Shopify: Verify API scopes
- For WooCommerce: Enable REST API in settings

#### 2. Data Mapping Errors

**Symptom**: Missing or incorrect data in target system

**Solutions**:
- Review transformation code nodes
- Check field name mappings
- Verify data types (string vs. number)
- Look for null/undefined values
- Add validation checks

#### 3. Rate Limiting

**Symptom**: 429 Too Many Requests errors

**Solutions**:
- Reduce sync frequency
- Implement exponential backoff
- Use batch processing
- Consider N8N's rate limiting features
- Contact API provider for rate limit increase

#### 4. Timeout Errors

**Symptom**: Workflows fail with timeout errors

**Solutions**:
- Increase timeout in HTTP Request nodes
- Reduce batch sizes
- Split large workflows into smaller ones
- Use webhook triggers instead of polling

#### 5. Missing Orders/Products

**Symptom**: Some items not syncing

**Solutions**:
- Check filter conditions
- Verify date/time ranges
- Review status filters
- Check for data validation failures
- Review error logs for failed items

### Debug Mode

Enable debug logging in N8N:

1. Set environment variable: `N8N_LOG_LEVEL=debug`
2. Restart N8N
3. Check logs in `~/.n8n/logs/`

### Workflow Execution History

View execution history in N8N:

1. Go to **Executions** tab
2. Filter by workflow
3. Click on execution to see details
4. Review each node's input/output

---

## 🔄 Maintenance

### Regular Maintenance Tasks

#### Daily
- [ ] Monitor workflow execution status
- [ ] Review error logs
- [ ] Check sync delays

#### Weekly
- [ ] Verify data consistency across platforms
- [ ] Review failed executions
- [ ] Check API rate limit usage
- [ ] Test critical workflows

#### Monthly
- [ ] Update N8N to latest version
- [ ] Review and optimize workflows
- [ ] Check credential expiration
- [ ] Update API versions if needed
- [ ] Review and archive old logs

### Backup Strategy

**Workflow Backups**:
```bash
# Export all workflows
n8n export:workflow --all --output=./backups/workflows-$(date +%Y%m%d).json

# Or manually export from N8N UI
```

**Credential Backups**:
- Store credentials securely (e.g., password manager)
- Document all API keys and tokens
- Keep backup credentials for emergency access

### Monitoring & Alerts

Set up monitoring for:

1. **Workflow Failures**: Alert on consecutive failures
2. **Sync Delays**: Alert if sync interval exceeds threshold
3. **Data Discrepancies**: Monitor order/product counts
4. **API Health**: Check API response times

**Recommended Tools**:
- N8N's built-in error workflow
- External monitoring (UptimeRobot, Pingdom)
- Log aggregation (ELK Stack, Grafana)

### Performance Optimization

1. **Database Optimization** (if using PostgreSQL):
   ```sql
   VACUUM ANALYZE;
   REINDEX DATABASE n8n;
   ```

2. **Workflow Optimization**:
   - Reduce unnecessary nodes
   - Use batch operations
   - Implement caching where appropriate
   - Optimize transformation code

3. **Resource Allocation**:
   - Monitor N8N memory usage
   - Adjust Node.js heap size if needed
   - Consider horizontal scaling for high volume

---

## 📊 Workflow Execution Schedule

| Workflow | Frequency | Best Time | Priority |
|----------|-----------|-----------|----------|
| Shopify Orders → API | 5 min | Always | High |
| WooCommerce Orders → API | 5 min | Always | High |
| API → Shopify Updates | 10 min | Always | High |
| API → WooCommerce Updates | 10 min | Always | High |
| Shopify Products Sync | 1 hour | Off-peak | Medium |
| WooCommerce Products Sync | 1 hour | Off-peak | Medium |
| Inventory Sync | 15 min | Always | High |

---

## 🔐 Security Best Practices

1. **Credentials Management**:
   - Use N8N's credential encryption
   - Never hardcode API keys in workflows
   - Rotate credentials regularly
   - Use environment variables for sensitive data

2. **API Security**:
   - Use HTTPS only
   - Implement IP whitelisting if possible
   - Monitor for unusual API activity
   - Set up API key rotation schedule

3. **Data Protection**:
   - Mask sensitive data in logs
   - Implement data retention policies
   - Comply with GDPR/privacy regulations
   - Encrypt data at rest and in transit

---

## 📞 Support & Contact

### JTL FFN API Support
- Documentation: https://ffn-sbx.api.jtl-software.com/api-docs/
- Support: [Contact JTL Support]

### N8N Support
- Documentation: https://docs.n8n.io/
- Community: https://community.n8n.io/
- GitHub: https://github.com/n8n-io/n8n

### Shopify Support
- Documentation: https://shopify.dev/docs
- Partner Support: https://partners.shopify.com/

### WooCommerce Support
- Documentation: https://woocommerce.com/documentation/
- Developer Docs: https://woocommerce.github.io/code-reference/

---

## 📝 Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2025-11-18 | Initial release with all 7 workflows |

---

## 📄 License

[Specify your license here]

---

## 🤝 Contributing

[Add contribution guidelines if applicable]

---

## ⚠️ Disclaimer

These workflows are provided as-is for integration purposes. Always test thoroughly in a staging environment before deploying to production. The authors are not responsible for any data loss or issues arising from the use of these workflows.

