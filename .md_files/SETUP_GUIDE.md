# N8N E-commerce Integration - Quick Setup Guide

This guide will walk you through setting up the N8N workflows for Shopify and WooCommerce integration with JTL FFN API.

## ⏱️ Estimated Setup Time: 2-3 hours

---

## Step-by-Step Setup

### Phase 1: Prerequisites (30 minutes)

#### 1.1 Install N8N

**Option A: Docker (Recommended)**
```bash
docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -v ~/.n8n:/home/node/.n8n \
  n8nio/n8n
```

**Option B: NPM**
```bash
npm install n8n -g
n8n start
```

**Option C: N8N Cloud**
- Sign up at https://n8n.io/cloud
- No installation required

#### 1.2 Access N8N
- Open browser: `http://localhost:5678`
- Create your admin account
- Complete initial setup

---

### Phase 2: Gather Credentials (30 minutes)

#### 2.1 JTL FFN API Credentials

1. **Login to JTL Portal**
   - Go to: https://ffn-sbx.api.jtl-software.com (sandbox) or production URL
   - Navigate to API settings

2. **Generate API Token**
   - Create new merchant API token
   - Copy token immediately (won't be shown again)
   - Save token securely

3. **Note Your Credentials**:
   ```
   API Base URL: https://ffn-sbx.api.jtl-software.com
   API Token: [YOUR_TOKEN_HERE]
   ```

#### 2.2 Shopify Credentials

1. **Access Shopify Admin**
   - Go to your Shopify admin panel
   - Navigate to: **Apps** → **Manage private apps** (or use Partner dashboard)

2. **Create Private App** (if not already done)
   - Click "Create new private app"
   - Name: "N8N Integration"
   - Contact email: your email

3. **Set Permissions**:
   - Products: Read and write
   - Orders: Read and write
   - Inventory: Read and write
   - Fulfillments: Read and write

4. **Generate API Credentials**
   - Click "Save"
   - Copy "Admin API access token"
   - Copy "API key" and "Password"

5. **Note Your Credentials**:
   ```
   Store URL: your-store.myshopify.com
   Access Token: [YOUR_TOKEN_HERE]
   API Version: 2024-01
   ```

#### 2.3 WooCommerce Credentials

1. **Access WordPress Admin**
   - Login to WordPress admin panel
   - Go to: **WooCommerce** → **Settings** → **Advanced** → **REST API**

2. **Create API Keys**
   - Click "Add key"
   - Description: "N8N Integration"
   - User: Select admin user
   - Permissions: Read/Write
   - Click "Generate API key"

3. **Copy Credentials**
   - Consumer Key: Copy immediately
   - Consumer Secret: Copy immediately
   - These will not be shown again!

4. **Note Your Credentials**:
   ```
   Store URL: https://your-woocommerce-store.com
   Consumer Key: ck_[YOUR_KEY_HERE]
   Consumer Secret: cs_[YOUR_SECRET_HERE]
   ```

---

### Phase 3: Configure N8N Credentials (15 minutes)

#### 3.1 Add JTL FFN API Credentials

1. In N8N, click **Credentials** (left sidebar)
2. Click **"+ Add Credential"**
3. Search for "HTTP Header Auth"
4. Configure:
   - **Credential Name**: `JTL FFN API Auth`
   - **Header Name**: `Authorization`
   - **Header Value**: `Bearer YOUR_API_TOKEN_HERE`
5. Click **Save**

#### 3.2 Add Shopify Credentials

1. Click **"+ Add Credential"**
2. Search for "Shopify API"
3. Configure:
   - **Credential Name**: `Shopify Account`
   - **Shop Subdomain**: `your-store` (without .myshopify.com)
   - **Access Token**: Your Shopify access token
   - **API Version**: `2024-01`
4. Click **Test** to verify
5. Click **Save**

#### 3.3 Add WooCommerce Credentials

1. Click **"+ Add Credential"**
2. Search for "WooCommerce API"
3. Configure:
   - **Credential Name**: `WooCommerce Account`
   - **Consumer Key**: Your consumer key
   - **Consumer Secret**: Your consumer secret
   - **WooCommerce URL**: `https://your-store.com`
4. Click **Test** to verify
5. Click **Save**

---

### Phase 4: Import Workflows (30 minutes)

#### 4.1 Import Order Workflows

1. **Shopify Orders to API**
   - In N8N, go to **Workflows**
   - Click **"Import from File"**
   - Select `01-shopify-orders-to-api.json`
   - Click **Import**

2. **API to Shopify Updates**
   - Click **"Import from File"**
   - Select `02-api-to-shopify-order-updates.json`
   - Click **Import**

3. **WooCommerce Orders to API**
   - Click **"Import from File"**
   - Select `03-woocommerce-orders-to-api.json`
   - Click **Import**

4. **API to WooCommerce Updates**
   - Click **"Import from File"**
   - Select `04-api-to-woocommerce-order-updates.json`
   - Click **Import**

#### 4.2 Import Product Workflows

1. **Shopify Products Sync**
   - Import `05-shopify-products-sync.json`

2. **WooCommerce Products Sync**
   - Import `06-woocommerce-products-sync.json`

#### 4.3 Import Inventory Workflow

1. **Inventory Sync**
   - Import `07-inventory-sync-api-to-stores.json`

---

### Phase 5: Configure Workflows (30 minutes)

#### 5.1 Update Credential References

For each imported workflow:

1. **Open the workflow**
2. **Click on each node** that requires credentials
3. **Select your credential** from the dropdown:
   - For Shopify nodes: Select "Shopify Account"
   - For WooCommerce nodes: Select "WooCommerce Account"
   - For HTTP Request nodes: Select "JTL FFN API Auth"
4. **Save the workflow**

#### 5.2 Configure Platform-Specific Settings

**For Shopify Workflows:**

1. Open `02-api-to-shopify-order-updates.json`
2. Find the "Add Tracking to Shopify Order" node
3. Update the URL to include your store domain:
   ```
   https://your-store.myshopify.com/admin/api/2024-01/orders/...
   ```

**For WooCommerce Workflows:**

1. Open `04-api-to-woocommerce-order-updates.json`
2. Find HTTP Request nodes
3. Update `{{$json["woocommerceUrl"]}}` with your actual URL if needed

**For Inventory Sync:**

1. Open `07-inventory-sync-api-to-stores.json`
2. Find "Update Shopify Inventory" node
3. Get your Shopify Location ID:
   ```bash
   # Using Shopify Admin API
   curl -X GET "https://your-store.myshopify.com/admin/api/2024-01/locations.json" \
     -H "X-Shopify-Access-Token: YOUR_TOKEN"
   ```
4. Replace `YOUR_DEFAULT_LOCATION_ID` with your actual location ID

---

### Phase 6: Testing (30 minutes)

#### 6.1 Test Order Sync - Shopify

1. **Open workflow**: `01-shopify-orders-to-api.json`
2. **Click "Execute Workflow"** button
3. **Check execution**:
   - All nodes should be green ✅
   - Review data in each node
4. **Verify in JTL FFN API**:
   - Check if orders appear in API
5. **Test reverse sync**:
   - Open `02-api-to-shopify-order-updates.json`
   - Add a tracking number in JTL FFN API
   - Execute workflow
   - Verify tracking appears in Shopify

#### 6.2 Test Order Sync - WooCommerce

1. **Create test order** in WooCommerce
2. **Execute**: `03-woocommerce-orders-to-api.json`
3. **Verify** order in JTL FFN API
4. **Execute**: `04-api-to-woocommerce-order-updates.json`
5. **Verify** updates in WooCommerce

#### 6.3 Test Product Sync

1. **Execute**: `05-shopify-products-sync.json`
2. **Verify** products in API
3. **Execute**: `06-woocommerce-products-sync.json`
4. **Verify** products in API

#### 6.4 Test Inventory Sync

1. **Update stock** in JTL FFN API
2. **Execute**: `07-inventory-sync-api-to-stores.json`
3. **Verify inventory** updated in Shopify
4. **Verify inventory** updated in WooCommerce

---

### Phase 7: Activate Workflows (10 minutes)

Once testing is successful:

1. **Open each workflow**
2. **Click the toggle** in top right to "Active"
3. **Verify schedule**:
   - Orders: Every 5 minutes
   - Order Updates: Every 10 minutes
   - Products: Every 1 hour
   - Inventory: Every 15 minutes

#### Recommended Activation Order:

1. ✅ Shopify Orders to API
2. ✅ WooCommerce Orders to API
3. ✅ API to Shopify Updates
4. ✅ API to WooCommerce Updates
5. ✅ Inventory Sync
6. ✅ Shopify Products Sync
7. ✅ WooCommerce Products Sync

---

## 🎯 Post-Setup Checklist

### Immediate (Day 1)
- [ ] All credentials configured and tested
- [ ] All workflows imported successfully
- [ ] Test orders synced correctly
- [ ] Tracking updates working
- [ ] Order completion working
- [ ] All workflows activated

### Short-term (Week 1)
- [ ] Monitor execution history daily
- [ ] Check error logs
- [ ] Verify data consistency
- [ ] Test edge cases (cancelled orders, refunds)
- [ ] Document any issues
- [ ] Optimize sync intervals if needed

### Ongoing
- [ ] Weekly execution review
- [ ] Monthly credential rotation
- [ ] Performance optimization
- [ ] Update API versions as needed

---

## 🚨 Common Setup Issues & Solutions

### Issue 1: Credential Test Fails

**Symptoms**: "Authentication failed" or 401 error

**Solutions**:
- ✅ Double-check API token/key is correct
- ✅ Verify no extra spaces in credentials
- ✅ Check token hasn't expired
- ✅ Ensure proper permissions granted
- ✅ For Shopify: Verify API version matches

### Issue 2: Workflows Won't Import

**Symptoms**: Import fails or corrupted

**Solutions**:
- ✅ Ensure JSON file is not corrupted
- ✅ Try re-downloading workflow files
- ✅ Check N8N version compatibility
- ✅ Import workflows one at a time

### Issue 3: No Data Syncing

**Symptoms**: Workflow executes but no data transfers

**Solutions**:
- ✅ Check filter conditions in IF nodes
- ✅ Verify orders/products exist in source
- ✅ Review transformation code for errors
- ✅ Check API endpoints are correct
- ✅ Verify data format matches expectations

### Issue 4: Shopify Location ID Error

**Symptoms**: Inventory sync fails for Shopify

**Solutions**:
```bash
# Get your location ID
curl -X GET \
  "https://YOUR-STORE.myshopify.com/admin/api/2024-01/locations.json" \
  -H "X-Shopify-Access-Token: YOUR_TOKEN"

# Look for "id" in response
# Update workflow with this ID
```

### Issue 5: WooCommerce API Disabled

**Symptoms**: 404 or "REST API disabled" error

**Solutions**:
1. Go to WooCommerce → Settings → Advanced → REST API
2. Ensure "Enable the REST API" is checked
3. Regenerate API keys if needed
4. Check permalink settings in WordPress

---

## 📊 Monitoring Your Integration

### N8N Execution Dashboard

1. **View Executions**:
   - Go to **Executions** tab
   - Filter by workflow
   - Review success/failure rates

2. **Set Up Alerts** (Optional):
   - Create error workflow
   - Connect to Slack/Email
   - Get notified on failures

### Data Verification Queries

**Check Order Count:**
```sql
-- In JTL FFN API dashboard
SELECT COUNT(*) FROM orders WHERE platform = 'shopify';
SELECT COUNT(*) FROM orders WHERE platform = 'woocommerce';
```

**Verify Inventory Sync:**
- Compare stock levels in stores vs. API
- Check last sync timestamp
- Verify variant inventory

### Performance Metrics to Track

| Metric | Target | How to Measure |
|--------|--------|----------------|
| Order Sync Delay | < 10 min | Time from order creation to API |
| Tracking Update Delay | < 15 min | Time from API update to store |
| Inventory Sync Delay | < 20 min | Time from API change to store |
| Workflow Success Rate | > 95% | N8N execution history |
| API Response Time | < 2 sec | HTTP Request node logs |

---

## 🔄 Maintenance Schedule

### Daily
- Check N8N dashboard for failed executions
- Review error logs

### Weekly
- Verify data consistency across platforms
- Check credential validity
- Review sync intervals

### Monthly
- Update N8N to latest version
- Rotate API credentials
- Optimize workflows
- Clean up old execution logs

---

## 📞 Getting Help

### N8N Community
- Forum: https://community.n8n.io/
- Discord: https://discord.gg/n8n

### API Documentation
- JTL FFN: https://ffn-sbx.api.jtl-software.com/api-docs/
- Shopify: https://shopify.dev/docs
- WooCommerce: https://woocommerce.github.io/woocommerce-rest-api-docs/

### Troubleshooting Steps
1. Check N8N execution logs
2. Verify credentials are active
3. Test API endpoints manually
4. Review workflow configuration
5. Check N8N community forum
6. Contact support if needed

---

## ✅ Setup Complete!

Once you've completed all phases, your integration should be:
- ✅ Automatically syncing orders every 5 minutes
- ✅ Updating tracking information every 10 minutes
- ✅ Syncing products every hour
- ✅ Updating inventory every 15 minutes
- ✅ Logging all operations for monitoring
- ✅ Handling errors gracefully

**Congratulations! Your e-commerce integration is now live! 🎉**

---

## 📈 Next Steps

1. **Monitor for 1 week** - Ensure stability
2. **Optimize intervals** - Adjust based on volume
3. **Add custom features** - Extend workflows as needed
4. **Scale up** - Add more stores if needed
5. **Implement analytics** - Track business metrics

---

## 💡 Pro Tips

1. **Start with longer intervals** during testing to avoid rate limits
2. **Use N8N's execution data** to debug issues
3. **Keep credentials in a password manager**
4. **Document any customizations** you make
5. **Set up Slack alerts** for critical errors
6. **Regular backups** of workflows and credentials
7. **Test in sandbox** before production deployment

---

**Need help?** Refer to the main README.md for detailed documentation and troubleshooting guides.

