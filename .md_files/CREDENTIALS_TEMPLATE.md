# Credentials Configuration Template

This template helps you organize all the credentials needed for your N8N e-commerce integration.

> ⚠️ **Security Warning**: This is a template only. Never commit actual credentials to version control!

---

## 📋 Credentials Checklist

Copy this template and fill in your actual credentials in a secure location (password manager, encrypted file, etc.)

---

## 🔐 JTL FFN API Credentials

### Sandbox Environment
```
API Base URL: https://ffn-sbx.api.jtl-software.com
API Token: [PASTE_YOUR_SANDBOX_TOKEN_HERE]
API Version: v1
Environment: Sandbox
```

### Production Environment
```
API Base URL: https://ffn.api.jtl-software.com
API Token: [PASTE_YOUR_PRODUCTION_TOKEN_HERE]
API Version: v1
Environment: Production
```

**N8N Configuration**:
- **Credential Type**: HTTP Header Auth
- **Credential Name**: `JTL FFN API Auth`
- **Header Name**: `Authorization`
- **Header Value**: `Bearer [YOUR_TOKEN]`

---

## 🛍️ Shopify Credentials

### Store Information
```
Store Name: [your-store-name]
Store URL: https://[your-store-name].myshopify.com
Admin Email: [admin@email.com]
```

### API Credentials (Method 1: Private App)
```
API Key: [YOUR_API_KEY]
Password: [YOUR_PASSWORD]
Shared Secret: [YOUR_SHARED_SECRET]
Access Token: [YOUR_ACCESS_TOKEN]
```

### API Credentials (Method 2: Custom App)
```
API Key: [YOUR_API_KEY]
Admin API Access Token: [YOUR_ACCESS_TOKEN]
Storefront API Access Token: [IF_NEEDED]
```

### API Configuration
```
API Version: 2024-01
Scopes Required:
  ✅ read_products
  ✅ write_products
  ✅ read_orders
  ✅ write_orders
  ✅ read_inventory
  ✅ write_inventory
  ✅ read_fulfillments
  ✅ write_fulfillments
```

### Shopify Location ID
```
Location ID: [YOUR_LOCATION_ID]
Location Name: [YOUR_LOCATION_NAME]
```

**How to get Location ID**:
```bash
curl -X GET "https://[your-store].myshopify.com/admin/api/2024-01/locations.json" \
  -H "X-Shopify-Access-Token: [YOUR_ACCESS_TOKEN]"
```

**N8N Configuration**:
- **Credential Type**: Shopify API
- **Credential Name**: `Shopify Account`
- **Shop Subdomain**: `[your-store-name]` (without .myshopify.com)
- **Access Token**: `[YOUR_ACCESS_TOKEN]`
- **API Version**: `2024-01`

---

## 🛒 WooCommerce Credentials

### Store Information
```
Store Name: [Your Store Name]
Store URL: https://[your-domain.com]
WordPress Admin URL: https://[your-domain.com]/wp-admin
Admin Email: [admin@email.com]
```

### REST API Credentials
```
Consumer Key: ck_[YOUR_CONSUMER_KEY]
Consumer Secret: cs_[YOUR_CONSUMER_SECRET]
```

### API Configuration
```
API Version: v3 (WC 3.5+)
Permissions: Read/Write
User: [Admin Username]
```

### Important WordPress Settings
```
Permalinks Structure: Post name (or any except Plain)
REST API Enabled: ✅ Yes
SSL Enabled: ✅ Yes (Recommended)
```

**How to generate API keys**:
1. Go to WooCommerce → Settings → Advanced → REST API
2. Click "Add key"
3. Description: "N8N Integration"
4. User: Select admin user
5. Permissions: Read/Write
6. Click "Generate API key"
7. Copy both keys immediately!

**N8N Configuration**:
- **Credential Type**: WooCommerce API
- **Credential Name**: `WooCommerce Account`
- **Consumer Key**: `ck_[YOUR_KEY]`
- **Consumer Secret**: `cs_[YOUR_SECRET]`
- **WooCommerce URL**: `https://[your-domain.com]`

---

## 🔔 Optional: Slack Notifications

If you want to receive error notifications via Slack:

```
Workspace: [Your Workspace Name]
Webhook URL: https://hooks.slack.com/services/[YOUR_WEBHOOK_URL]
Channel: #n8n-alerts
```

**N8N Configuration**:
- **Credential Type**: Slack API
- **Credential Name**: `Slack Notifications`
- **Access Token**: `[YOUR_SLACK_TOKEN]`

---

## 📧 Optional: Email Notifications

If you want to receive error notifications via email:

### SMTP Settings
```
SMTP Host: smtp.gmail.com (or your provider)
SMTP Port: 587
Username: [your-email@gmail.com]
Password: [app-specific-password]
From Address: [notifications@yourdomain.com]
```

**N8N Configuration**:
- **Credential Type**: SMTP
- **Credential Name**: `Email Notifications`

---

## 🔐 Security Best Practices

### DO's ✅

1. **Use Password Manager**
   - Store all credentials in a secure password manager (1Password, LastPass, Bitwarden)

2. **Enable 2FA**
   - Enable two-factor authentication on all platforms

3. **Rotate Regularly**
   - Rotate API keys every 90 days
   - Set calendar reminders

4. **Use Environment Variables**
   - For self-hosted N8N, use environment variables for sensitive data

5. **Backup Credentials**
   - Keep encrypted backup of credentials
   - Store in multiple secure locations

6. **Limit Permissions**
   - Only grant minimum required permissions
   - Review permissions quarterly

7. **Monitor Usage**
   - Regularly review API usage logs
   - Set up alerts for unusual activity

### DON'Ts ❌

1. **Never Commit to Git**
   - Never commit credentials to version control
   - Add credentials file to `.gitignore`

2. **Never Share via Email**
   - Don't send credentials via unencrypted email
   - Use secure sharing tools

3. **Never Hardcode**
   - Don't hardcode credentials in workflows
   - Always use N8N credential system

4. **Never Use Production in Testing**
   - Don't use production credentials for testing
   - Use sandbox/test credentials

5. **Never Share Accounts**
   - Don't share credentials between team members
   - Create separate credentials for each user

---

## 📝 Credential Testing Checklist

Before activating workflows, test each credential:

### JTL FFN API
```bash
# Test API connection
curl -X GET "https://ffn-sbx.api.jtl-software.com/v1/merchant/products" \
  -H "Authorization: Bearer [YOUR_TOKEN]"

# Expected: 200 OK response
```

### Shopify
```bash
# Test Shopify API
curl -X GET "https://[your-store].myshopify.com/admin/api/2024-01/shop.json" \
  -H "X-Shopify-Access-Token: [YOUR_TOKEN]"

# Expected: Shop details in response
```

### WooCommerce
```bash
# Test WooCommerce API
curl "https://[your-domain.com]/wp-json/wc/v3/products" \
  -u "ck_[YOUR_KEY]:cs_[YOUR_SECRET]"

# Expected: Product list in response
```

### N8N Credential Test
1. Go to N8N Credentials page
2. Click on each credential
3. Click "Test" button
4. Verify green checkmark appears

---

## 🔄 Credential Rotation Schedule

| Credential Type | Rotation Frequency | Last Rotated | Next Rotation |
|-----------------|-------------------|--------------|---------------|
| JTL FFN API Token | Every 90 days | [DATE] | [DATE] |
| Shopify Access Token | Every 180 days | [DATE] | [DATE] |
| WooCommerce Keys | Every 180 days | [DATE] | [DATE] |
| Slack Webhook | Yearly | [DATE] | [DATE] |
| SMTP Password | Every 90 days | [DATE] | [DATE] |

---

## 📞 Emergency Access

In case of lost credentials:

### JTL FFN API
```
Contact: JTL Support
Email: support@jtl-software.com
Portal: [Customer Portal URL]
Account ID: [YOUR_ACCOUNT_ID]
```

### Shopify
```
Store Owner Email: [owner@email.com]
Partner Account: [If applicable]
Support: https://help.shopify.com/
Emergency Access: Store owner can regenerate
```

### WooCommerce
```
WordPress Admin: [admin-username]
Server Access: [hosting-provider]
Emergency Access: Can regenerate via WordPress admin
```

---

## 🔑 Credential Storage Options

### Option 1: N8N Built-in (Recommended)
- Credentials stored encrypted in N8N database
- Accessed via credential ID
- ✅ Most secure for N8N workflows

### Option 2: Environment Variables
```bash
# For self-hosted N8N
export JTL_FFN_TOKEN="your_token"
export SHOPIFY_TOKEN="your_token"
export WOO_KEY="your_key"
export WOO_SECRET="your_secret"
```

### Option 3: External Secrets Manager
- AWS Secrets Manager
- Azure Key Vault
- HashiCorp Vault
- Google Secret Manager

---

## 📋 Onboarding Checklist

Use this when setting up for a new team member:

- [ ] Created JTL FFN API sandbox credentials
- [ ] Created Shopify test store access
- [ ] Created WooCommerce test site access
- [ ] Documented all credentials in password manager
- [ ] Configured N8N credentials
- [ ] Tested all API connections
- [ ] Set up Slack notifications (optional)
- [ ] Set up email notifications (optional)
- [ ] Added calendar reminders for rotation
- [ ] Reviewed security best practices
- [ ] Documented emergency access procedures

---

## 🚨 Compromised Credentials - Action Plan

If credentials are compromised:

### Immediate Actions (Within 1 hour)
1. ✅ Revoke compromised credentials immediately
2. ✅ Generate new credentials
3. ✅ Update N8N workflows
4. ✅ Notify team members
5. ✅ Review access logs for unauthorized activity

### Short-term Actions (Within 24 hours)
1. ✅ Rotate all related credentials
2. ✅ Enable additional security measures (2FA, IP whitelist)
3. ✅ Document incident
4. ✅ Review security procedures

### Long-term Actions (Within 1 week)
1. ✅ Conduct security audit
2. ✅ Update security policies
3. ✅ Additional training for team
4. ✅ Implement additional monitoring

---

## 📧 Support Contacts

| Issue Type | Contact |
|------------|---------|
| JTL FFN API | support@jtl-software.com |
| Shopify | https://help.shopify.com/ |
| WooCommerce | https://woocommerce.com/support/ |
| N8N | https://community.n8n.io/ |

---

**Template Version**: 1.0.0  
**Last Updated**: 2025-11-18

---

> 💡 **Tip**: Print this checklist and keep it in a secure location for quick reference during setup or incidents.

