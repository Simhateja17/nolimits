# Shopify OAuth 2.0 Setup Guide

## Why OAuth 2.0?
Shopify has deprecated API key/password authentication. All new integrations must use OAuth 2.0.

---

## Step 1: Create a Custom App in Shopify

1. **Go to Shopify Admin**
   - Log in to your Shopify store admin panel
   - URL: `https://your-store.myshopify.com/admin`

2. **Navigate to Apps**
   - Go to **Settings** → **Apps and sales channels**
   - Click **Develop apps** (or **Build custom app**)

3. **Create New App**
   - Click **Create an app**
   - Enter app name: `n8n Integration` (or any name you prefer)
   - Enter app developer: Your name/company
   - Click **Create app**

4. **Configure API Scopes**
   - Click **Configure Admin API scopes**
   - Select the following scopes:
     - ✅ `read_products`
     - ✅ `write_products`
     - ✅ `read_orders`
     - ✅ `write_orders`
     - ✅ `read_inventory`
     - ✅ `write_inventory`
     - ✅ `read_fulfillments`
     - ✅ `write_fulfillments`
   - Click **Save**

5. **Install the App**
   - Click **Install app** button
   - Review permissions and click **Install**

6. **Get OAuth Credentials**
   - After installation, you'll see:
     - **Client ID** (API Key)
     - **Client Secret** (API Secret Key)
   - **Copy both values** - you'll need them in n8n

---

## Step 2: Configure OAuth 2.0 in n8n

### Option A: Using n8n's Built-in Shopify OAuth2 Node

1. **Open n8n Credentials**
   - Go to **Credentials** → **Add Credential**
   - Search for **Shopify OAuth2 API**
   - Click to create

2. **Fill in OAuth Details**
   - **Credential Name**: `Shopify account 2` (or your preferred name)
   - **Client ID**: Paste the **Client ID** from Shopify
   - **Client Secret**: Paste the **Client Secret** from Shopify
   - **Shop Subdomain**: `your-store` (without `.myshopify.com`)
   - **Scopes**: Leave default or add: `read_products,write_products,read_orders,write_orders,read_inventory,write_inventory`

3. **Connect to Shopify**
   - Click **Connect my account** button
   - You'll be redirected to Shopify
   - **Authorize** the app
   - You'll be redirected back to n8n
   - The credentials should now show as **Connected** ✅

4. **Save Credentials**
   - Click **Save** in n8n

---

## Step 3: Update Workflow Credentials

1. **Open the Workflow**
   - Go to **Workflows** → Open `JTL FFN API → Shopify Order Updates`

2. **Update Each Shopify Node**
   - Click on **"Get Shopify Order"** node
   - In **Credential to connect with**, select your new OAuth2 credential
   - Repeat for:
     - **"Add Tracking to Shopify Order"** node
     - **"Close Shopify Order"** node
     - **"Archive Order in Shopify"** node

3. **Save and Test**
   - Click **Save** workflow
   - Click **Execute Workflow** to test
   - The error should be gone! ✅

---

## Troubleshooting

### Error: "refreshToken is required"
- **Cause**: Using old API key/password credentials
- **Fix**: Delete old credentials and create new OAuth2 credentials

### Error: "Invalid redirect URI"
- **Cause**: Redirect URI mismatch
- **Fix**: 
  1. In n8n, when creating OAuth2 credentials, copy the **Redirect URI** shown
  2. In Shopify app settings, add this redirect URI to **Allowed redirection URL(s)**

### Error: "Insufficient permissions"
- **Cause**: Missing API scopes
- **Fix**: 
  1. Go to Shopify app settings
  2. Add missing scopes (see Step 1.4 above)
  3. Re-install the app
  4. Re-connect in n8n

### Error: "Shop subdomain is invalid"
- **Cause**: Wrong subdomain format
- **Fix**: Use only the subdomain part (e.g., `my-store`), not the full URL

---

## Quick Checklist

- [ ] Created Custom App in Shopify
- [ ] Configured all required API scopes
- [ ] Installed the app in Shopify
- [ ] Copied Client ID and Client Secret
- [ ] Created OAuth2 credentials in n8n
- [ ] Connected account (authorized in Shopify)
- [ ] Updated all Shopify nodes in workflow
- [ ] Tested workflow execution
- [ ] No more "refreshToken" errors! ✅

---

## Notes

- **OAuth2 tokens expire**: n8n will automatically refresh them
- **Multiple stores**: Create separate OAuth2 credentials for each Shopify store
- **Security**: Never share your Client Secret publicly
- **API Version**: n8n will use the latest compatible API version automatically

---

## Need Help?

If you're still having issues:
1. Check n8n execution logs for detailed error messages
2. Verify all scopes are enabled in Shopify
3. Try disconnecting and reconnecting the OAuth2 credentials
4. Make sure you're using the correct shop subdomain format

