# Digital XO CRM - Detailed Setup Guide

This guide walks through every step to get your Digital XO CRM running.

## Table of Contents
1. [Airtable Setup](#1-airtable-setup)
2. [Slack App Setup](#2-slack-app-setup)
3. [Google Cloud / Gmail Setup](#3-google-cloud--gmail-setup)
4. [Tavily Setup](#4-tavily-setup)
5. [OpenAI Setup](#5-openai-setup)
6. [n8n Configuration](#6-n8n-configuration)
7. [Testing](#7-testing)

---

## 1. Airtable Setup

### Create the Base

1. Go to [airtable.com](https://airtable.com)
2. Click **+ Create a base**
3. Name it "Defense Technology CRM" (or your preference)

### Create the Stakes Table

Create a table named `Stakes` with these fields:

| Field Name | Field Type | Configuration |
|------------|------------|---------------|
| Name | Single line text | Primary field |
| Org | Single line text | - |
| Role | Single line text | - |
| Email | Email | - |
| Category | Single select | Options: Prime Contractor, Startup, Academic, Government, Investor, Other |
| Partition | Single select | Options: Air Force, Navy, Army, Space Force, OSD, Industry, Academia, VC |
| Readiness_Score | Number | Integer, 0-100 |
| Notes | Long text | Enable rich text |
| Added_Date | Date | Include time field |
| Added_By | Single line text | Optional |
| Last_Contacted | Date | Optional |
| Next_Action | Single line text | Optional |

### Get Your IDs

From your Airtable URL `https://airtable.com/appXXXXXX/tblYYYYYY/viwZZZZZZ`:
- **Base ID:** `appXXXXXX`
- **Table ID:** `tblYYYYYY`

### Generate Personal Access Token

1. Go to [airtable.com/create/tokens](https://airtable.com/create/tokens)
2. Click **Create new token**
3. Name: "n8n Digital XO"
4. Add scopes:
   - `data.records:read`
   - `data.records:write`
   - `schema.bases:read`
5. Under **Access**, click "Add a base" and select your CRM base
6. Click **Create token**
7. **Copy the token immediately** (starts with `pat.`)

---

## 2. Slack App Setup

### Create the App

1. Go to [api.slack.com/apps](https://api.slack.com/apps)
2. Click **Create New App**
3. Select **From scratch**
4. App Name: "Digital XO"
5. Select your workspace
6. Click **Create App**

### Add Slash Commands

1. In the app settings, click **Slash Commands**
2. Click **Create New Command**

**First Command:**
- Command: `/add-contact`
- Request URL: `https://your-n8n-instance.com/webhook/add-contact`
- Short Description: "Add a contact to the CRM"
- Usage Hint: "[name, org, role, email, context]"

**Second Command:**
- Command: `/prep`
- Request URL: `https://your-n8n-instance.com/webhook/prep`
- Short Description: "Get meeting prep briefing"
- Usage Hint: "[contact name or org]"

### Install the App

1. Go to **Install App** in the sidebar
2. Click **Install to Workspace**
3. Authorize the permissions

### (Optional) Bot Token for Confirmations

If you want the Slack: Confirm Intake node to work:

1. Go to **OAuth & Permissions**
2. Under **Scopes → Bot Token Scopes**, add:
   - `chat:write`
   - `chat:write.public`
3. Reinstall the app
4. Copy the **Bot User OAuth Token** (starts with `xoxb-`)

---

## 3. Google Cloud / Gmail Setup

### Create Google Cloud Project

1. Go to [console.cloud.google.com](https://console.cloud.google.com)
2. Create a new project (or select existing)
3. Name it "n8n Digital XO"

### Enable Gmail API

1. Go to **APIs & Services → Library**
2. Search for "Gmail API"
3. Click **Enable**

### Create OAuth Credentials

1. Go to **APIs & Services → Credentials**
2. Click **Create Credentials → OAuth client ID**
3. If prompted, configure consent screen:
   - User type: **External**
   - App name: "n8n Digital XO"
   - User support email: Your email
   - Developer contact: Your email
   - Save and continue through scopes (no changes needed)
   - Add your email as a **Test user**
4. Back to credentials, create OAuth client ID:
   - Application type: **Web application**
   - Name: "n8n"
   - Authorized redirect URIs: Get this from n8n (see below)

### Get n8n Redirect URI

1. In n8n, go to **Credentials → Add Credential → Gmail OAuth2**
2. Look for **OAuth Redirect URL** - copy this
3. Paste into Google Cloud's Authorized redirect URIs
4. Click **Create**
5. Copy the **Client ID** and **Client Secret**

### Complete n8n Gmail Credential

1. Back in n8n Gmail OAuth2 credential
2. Paste Client ID and Client Secret
3. Click **Sign in with Google**
4. Select your account (must be in test users list)
5. Allow permissions
6. Save credential

---

## 4. Tavily Setup

1. Go to [tavily.com](https://tavily.com)
2. Sign up for an account
3. Go to your dashboard
4. Copy your **API Key**

Tavily offers 1,000 free searches/month, which is plenty for testing.

---

## 5. OpenAI Setup

1. Go to [platform.openai.com](https://platform.openai.com)
2. Sign up or log in
3. Go to **API Keys**
4. Click **Create new secret key**
5. Name it "n8n Digital XO"
6. Copy the key immediately

Ensure you have credits loaded or a payment method on file.

---

## 6. n8n Configuration

### Import the Workflow

1. Download `Defense_Technology_CRM_Sanitized.json`
2. In n8n, click **Workflows → Import from File**
3. Select the JSON file

### Create Credentials

#### Airtable Personal Access Token
1. **Credentials → Add Credential → Airtable Personal Access Token**
2. Paste your token (from step 1)
3. Save

#### OpenAI API
1. **Credentials → Add Credential → OpenAI API**
2. Paste your API key
3. Save

#### Gmail OAuth2
(Already done in step 3)

### Update Workflow Placeholders

Open the workflow and update these nodes:

#### Airtable Nodes (x2)
- "Airtable: Append to Stakes"
- "Airtable: Search Stakes"

For each:
1. Click the node
2. Under **Base**, select your base or enter ID
3. Under **Table**, select "Stakes" or enter table ID
4. Select your Airtable credential

#### Tavily HTTP Request Node
- "HTTP: Tavily Web Search"

1. Click the node
2. Find the `api_key` parameter
3. Replace `YOUR_TAVILY_API_KEY` with your actual key

#### OpenAI Model Nodes (x4)
- "OpenAI Chat Model"
- "OpenAI Chat Model1"
- "OpenAI Chat Model2"
- "OpenAI Chat Model3"

For each:
1. Click the node
2. Select your OpenAI credential

#### Gmail Node
- "Gmail: Recent Messages"

1. Click the node
2. Select your Gmail credential

#### (Optional) Slack Node
- "Slack: Confirm Intake"

If you want confirmation messages:
1. Click the node
2. Create a Slack API credential with your bot token
3. Select the credential

Or delete/disable this node if not needed.

---

## 7. Testing

### Activate the Workflow
Toggle the **Active** switch in the top right

### Test Add Contact

In Slack:
```
/add-contact John Smith, Acme Defense, VP Engineering, john@acme.com - met at conference, interested in AI partnerships
```

Expected:
- Slack confirmation message (if configured)
- New record in Airtable

### Test Prep Briefing

In Slack:
```
/prep John Smith
```

Expected:
- Field brief posted back to Slack
- Contains BLUF, Recent Comms, Strategic Intel, Recommended Approach

### Debug Common Issues

**"dispatch_failed" in Slack:**
- Check workflow is Active
- Verify webhook URLs match exactly
- Test webhook directly: `curl -X POST https://your-n8n/webhook/add-contact`

**Airtable errors:**
- Verify base/table IDs are correct
- Check PAT has access to the specific base
- Ensure field names match exactly (case-sensitive!)

**Gmail errors:**
- Re-authenticate the credential
- Verify you're in the test users list
- Check Gmail API is enabled

**Empty Tavily results:**
- Verify API key is correct
- Check query isn't too restrictive
- Try the API directly: `curl -X POST https://api.tavily.com/search -d '{"api_key":"...", "query":"test"}'`

---

## Next Steps

Once everything is working:

1. **Add sample contacts** to test the full flow
2. **Customize the Digital XO prompt** for your domain
3. **Add more Airtable fields** as needed
4. **Consider the Calendly integration** for proactive briefings

---

## Support

If you encounter issues:
1. Check the n8n execution logs for error details
2. Test each node individually using "Test step"
3. Verify all credentials are working
4. Check API rate limits haven't been exceeded
