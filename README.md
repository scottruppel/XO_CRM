# Digital XO CRM - AI-Powered Contact Intelligence System

An n8n workflow that transforms Slack commands into AI-powered CRM operations and executive briefings. Built for professionals who need instant, synthesized intelligence before meetings.

![n8n](https://img.shields.io/badge/n8n-workflow-orange)
![License](https://img.shields.io/badge/license-MIT-blue)

## 🎯 What It Does

**Two Slack commands. Instant intelligence.**

### `/add-contact` - AI-Powered Contact Intake
Drop unstructured text into Slack, get a structured CRM record:

```
/add-contact Met Jane Doe at the defense conference, she's Director of BD 
at Company X, very interested in autonomous systems partnerships. 
jane.doe@companyx.com - hot lead
```

The AI extracts: name, organization, role, email, category, and even infers a readiness score.

### `/prep` - Executive Briefing Generation
Request a meeting prep, get a synthesized field brief:

```
/prep Jane Chen
```

Returns a complete briefing with:
- **BLUF** (Bottom Line Up Front)
- **Recent Comms** (Gmail history summary)
- **Strategic Intel** (Web search results)
- **Recommended Approach** (Tactical conversation guidance)

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                         INTAKE FLOW                                  │
│  Slack /add-contact → AI Parse → Structure → Airtable → Confirm     │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                         INTEL FLOW                                   │
│  Slack /prep → AI Extract Name → Airtable Search → IF Found?        │
│       ├─→ Gmail Search ────────────┐                                │
│       └─→ AI Query Gen → Tavily ───┴─→ Merge → Digital XO → Slack   │
└─────────────────────────────────────────────────────────────────────┘
```

## 📋 Prerequisites

### Accounts Required
- [n8n](https://n8n.io) (self-hosted or cloud)
- [Airtable](https://airtable.com) (free tier works)
- [Slack](https://slack.com) workspace with admin access
- [OpenAI](https://platform.openai.com) API key
- [Gmail](https://gmail.com) account (for email intelligence)
- [Tavily](https://tavily.com) API key (for web search)

### Technical Requirements
- n8n version 1.0+ 
- Network access to external APIs
- Slack app with slash command permissions

## 🚀 Quick Start

### 1. Import the Workflow
1. Download `Defense_Technology_CRM_Sanitized.json`
2. In n8n: **Workflows → Import from File**
3. Select the JSON file

### 2. Set Up Airtable
Create a base with a table named `Stakes` containing these fields:

| Field | Type | Description |
|-------|------|-------------|
| Name | Single line text | Contact's full name |
| Org | Single line text | Organization name |
| Role | Single line text | Job title |
| Email | Email | Primary email |
| Category | Single select | Prime Contractor, Startup, Academic, Government, Investor, Other |
| Partition | Single select | Air Force, Navy, Army, Space Force, OSD, Industry, Academia, VC |
| Readiness_Score | Number (0-100) | Lead readiness assessment |
| Notes | Long text | Context and relationship notes |
| Added_Date | Date with time | When record was created |

### 3. Create Slack App
1. Go to [api.slack.com/apps](https://api.slack.com/apps)
2. Create New App → From scratch
3. Add **Slash Commands**:
   - `/add-contact` → Your n8n webhook URL + `/add-contact`
   - `/prep` → Your n8n webhook URL + `/prep`
4. Install to workspace

### 4. Configure Credentials in n8n

Create these credentials:

| Credential Type | Configuration |
|-----------------|---------------|
| **Airtable Personal Access Token** | Generate at airtable.com/create/tokens with `data.records:read`, `data.records:write`, `schema.bases:read` scopes |
| **OpenAI API** | Your OpenAI API key |
| **Gmail OAuth2** | OAuth credentials from Google Cloud Console |
| **Slack API** | Bot token from your Slack app (optional - only needed for Slack: Confirm Intake node) |

### 5. Update Placeholder Values

Search and replace these placeholders in the workflow:

| Placeholder | Replace With |
|-------------|--------------|
| `YOUR_AIRTABLE_BASE_ID` | Your Airtable base ID (from URL: airtable.com/appXXXXXXX) |
| `YOUR_AIRTABLE_TABLE_ID` | Your Stakes table ID (from URL) |
| `YOUR_TAVILY_API_KEY` | Your Tavily API key |

### 6. Activate and Test

1. Toggle the workflow to **Active**
2. In Slack: `/add-contact Test Person, Test Company, test@example.com`
3. Verify record appears in Airtable
4. Run `/prep Test Person` to generate a briefing

## 🔧 Configuration Reference

### Webhook URLs
After importing, your webhook URLs will be:
- **Add Contact:** `https://your-n8n-instance/webhook/add-contact`
- **Prep Intel:** `https://your-n8n-instance/webhook/prep`

### Model Selection
The workflow uses `gpt-4o-mini` by default for cost efficiency. For higher quality briefings, change to `gpt-4o` in the OpenAI Chat Model nodes.

### Readiness Score Logic
Automatic scoring based on context keywords:
- **80**: "active", "urgent", "funded"
- **60**: "interested", "exploring"
- **30**: "cold", "dormant"
- **50**: Default (no keywords detected)

## 💡 Customization

### Modify the Digital XO Persona
Edit the system prompt in the "AI: Digital XO Synthesis" node to change:
- Briefing format
- Tone and style
- Domain-specific terminology
- Readiness score interpretation

### Add New Categories/Partitions
Update the Airtable field options and the AI parsing prompt to include new categories relevant to your domain.

### Change Web Search Domains
In the Tavily HTTP request node, modify the `include_domains` parameter to prioritize industry-specific news sources.

## 📊 Cost Estimation

Per briefing (~2,000-4,000 tokens):
- **GPT-4o-mini:** ~$0.01-0.02
- **GPT-4o:** ~$0.05-0.10
- **Tavily:** ~$0.01 per search

Monthly estimate (50 briefings): **$1-5**

## 🐛 Troubleshooting

### "dispatch_failed" from Slack
- Verify webhook URL is correct
- Ensure workflow is **Active**
- Check n8n is accessible from internet

### Airtable "INVALID_PERMISSIONS"
- Regenerate Personal Access Token
- Verify token has access to the specific base
- Ensure Editor (not Viewer) permissions

### Gmail OAuth Errors
- Add yourself as test user in Google Cloud Console
- Re-authenticate the credential in n8n

### Empty Web Search Results
- Check Tavily API key is valid
- Simplify the search query (shorter is better)
- Remove restrictive domain filters

## 📁 File Structure

```
digital-xo-crm/
├── Defense_Technology_CRM_Sanitized.json  # Main workflow
├── README.md                               # This file
├── SETUP.md                                # Detailed setup guide
└── airtable-schema.md                      # Airtable table template
```

## 🤝 Contributing

This workflow is open source. Contributions welcome:
- Bug fixes
- New intelligence sources
- Alternative LLM support
- Additional CRM integrations

## 📜 License

MIT License - Use freely, attribution appreciated.

## 🙏 Credits

Built with:
- [n8n](https://n8n.io) - Workflow automation
- [OpenAI](https://openai.com) - LLM intelligence
- [Tavily](https://tavily.com) - Web search API
- [Airtable](https://airtable.com) - Database backend

---

**Questions?** Open an issue or reach out on LinkedIn.
