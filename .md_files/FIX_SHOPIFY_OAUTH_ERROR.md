# 🔧 Fix "refreshToken is required" Error

## 🎯 Quick Fix Steps

### Step 1: Identify Which Node is Failing

1. Open the workflow in n8n
2. Check the execution log
3. Find which Shopify node shows the error:
   - "Get Shopify Order"
   - "Add Tracking to Shopify Order"
   - "Close Shopify Order"
   - "Archive Order in Shopify"

---

## Step 2: Fix Credentials in n8n

### Option A: Use Your Existing OAuth2 Credentials

If you already have OAuth2 credentials set up (like "Shopify account 2" from your other workflow):

1. **Open the workflow** in n8n
2. **Click on each Shopify node** (one by one):
   - "Get Shopify Order"
   - "Add Tracking to Shopify Order"
   - "Close Shopify Order"
   - "Archive Order in Shopify"
3. **In each node:**
   - Click on **"Credential to connect with"** dropdown
   - Select your existing OAuth2 credential (e.g., "Shopify account 2")
   - Make sure it shows as **"Connected"** ✅
4. **Save the workflow**

### Option B: Create New OAuth2 Credentials

If you don't have OAuth2 credentials yet:

1. **Go to Credentials** → **Add Credential**
2. **Search for "Shopify OAuth2 API"**
3. **Fill in:**
   - **Credential Name**: `Shopify account 2` (or your preferred name)
   - **Client ID**: From your Shopify Custom App
   - **Client Secret**: From your Shopify Custom App
   - **Shop Subdomain**: `your-store` (without `.myshopify.com`)
4. **Click "Connect my account"**
   - You'll be redirected to Shopify
   - **Authorize** the app
   - You'll be redirected back to n8n
   - Should show as **"Connected"** ✅
5. **Save credentials**
6. **Update workflow nodes** (see Option A above)

---

## Step 3: Verify Credentials Are Connected

For each Shopify node in the workflow:

1. Click on the node
2. Check the credential dropdown
3. It should show:
   - ✅ **"Connected"** status
   - ✅ Green checkmark or "Authorized"
   - ❌ NOT "Not connected" or "Disconnected"

If it shows "Not connected":
- Click **"Connect my account"** or **"Reconnect"**
- Authorize in Shopify
- Should show as connected ✅

---

## Step 4: Test the Workflow

1. **Save the workflow**
2. **Click "Execute Workflow"** (test mode)
3. **Check the execution log:**
   - Should NOT see "refreshToken is required" error
   - Should see successful API calls ✅

---

## 🔍 Troubleshooting

### Error: "Credential not found"
- **Cause**: The credential ID in the workflow doesn't match any credential in n8n
- **Fix**: 
  1. Delete the credential reference in the node
  2. Re-select the correct credential from the dropdown

### Error: "Invalid redirect URI"
- **Cause**: Redirect URI mismatch between n8n and Shopify
- **Fix**: 
  1. In n8n, when creating OAuth2 credentials, copy the **Redirect URI** shown
  2. In Shopify app settings → **Allowed redirection URL(s)**, add this URI
  3. Re-connect the credentials

### Error: "Insufficient permissions"
- **Cause**: Missing API scopes in Shopify app
- **Fix**: 
  1. Go to Shopify app settings
  2. Add missing scopes: `read_orders`, `write_orders`, `read_fulfillments`, `write_fulfillments`
  3. Re-install the app
  4. Re-connect in n8n

### Error: Still getting "refreshToken is required"
- **Cause**: Credential is still using old API key/password method
- **Fix**: 
  1. **Delete the old credential** (if it's using API key/password)
  2. **Create a NEW OAuth2 credential** (see Option B above)
  3. **Update all nodes** to use the new OAuth2 credential

---

## ✅ Checklist

- [ ] Identified which node is failing
- [ ] Created/selected OAuth2 credentials (not API key/password)
- [ ] Connected credentials (shows "Connected" ✅)
- [ ] Updated all 4 Shopify nodes in workflow
- [ ] Saved the workflow
- [ ] Tested workflow execution
- [ ] No more "refreshToken" errors ✅

---

## 🎯 Most Common Issue

**The credential is still using the old API key/password method instead of OAuth2.**

**Solution**: Create a NEW OAuth2 credential and use that instead of the old one.

---

## 📝 Quick Reference

**Correct Credential Type**: `Shopify OAuth2 API` ✅
**Wrong Credential Type**: `Shopify API` (API key/password) ❌

**How to check:**
- Go to Credentials in n8n
- Click on your Shopify credential
- If it asks for "API Key" and "Password" → ❌ Wrong (old method)
- If it asks for "Client ID" and "Client Secret" → ✅ Correct (OAuth2)

