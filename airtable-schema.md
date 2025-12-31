# Airtable Schema - Stakes Table

Use this as a reference when setting up your Airtable base, or copy this prompt into Airtable's AI assistant to generate the table automatically.

---

## Airtable AI Prompt

Copy and paste this into Airtable Omni or the table creation assistant:

```
Create a table called "Stakes" for a CRM system that tracks contacts and organizations. 

Required Fields:
1. Name (Single line text) - Primary field. Contact's full name.
2. Org (Single line text) - Organization or company name.
3. Role (Single line text) - Contact's job title or position.
4. Email (Email) - Primary email address.
5. Category (Single select) - Options: Prime Contractor, Startup, Academic, Government, Investor, Other
6. Partition (Single select) - Options: Air Force, Navy, Army, Space Force, OSD, Industry, Academia, VC
7. Readiness_Score (Number, integer 0-100) - Lead readiness score. Default: 50
8. Notes (Long text) - Context and relationship notes.
9. Added_Date (Date with time) - When record was created.

Optional Fields:
10. Added_By (Single line text) - Who added the contact.
11. Last_Contacted (Date) - Most recent interaction date.
12. Next_Action (Single line text) - Pending follow-up item.
13. LinkedIn (URL) - LinkedIn profile.
14. Phone (Phone number) - Direct phone.
15. Priority (Single select) - Options: Critical, High, Medium, Low

Create sample records for testing.
```

---

## Manual Field Configuration

### Core Fields

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| **Name** | Single line text | Yes | Primary field |
| **Org** | Single line text | Yes | |
| **Role** | Single line text | No | |
| **Email** | Email | Yes | Used for Gmail search |
| **Category** | Single select | Yes | See options below |
| **Partition** | Single select | Yes | See options below |
| **Readiness_Score** | Number | Yes | Integer 0-100 |
| **Notes** | Long text | No | Enable rich text formatting |
| **Added_Date** | Date | Yes | Include time field |

### Category Options

| Option | Description |
|--------|-------------|
| Prime Contractor | Large defense contractors (Lockheed, Raytheon, etc.) |
| Startup | Early-stage or growth companies |
| Academic | Universities, research institutions |
| Government | DoD, federal agencies |
| Investor | VCs, corporate venture, family offices |
| Other | Doesn't fit above categories |

### Partition Options

| Option | Description |
|--------|-------------|
| Air Force | USAF-aligned contacts |
| Navy | USN-aligned contacts |
| Army | USA-aligned contacts |
| Space Force | USSF-aligned contacts |
| OSD | Office of Secretary of Defense |
| Industry | Commercial/defense industry |
| Academia | Academic institutions |
| VC | Venture capital |

### Optional Enhancement Fields

| Field | Type | Purpose |
|-------|------|---------|
| Added_By | Single line text | Track who added the contact (Slack user ID) |
| Last_Contacted | Date | Track engagement recency |
| Next_Action | Single line text | Pending commitments/follow-ups |
| LinkedIn | URL | Quick access to profile |
| Phone | Phone number | Direct contact |
| Priority | Single select | Critical/High/Medium/Low |
| Source | Single select | Slack/Calendly/Manual/Conference |
| Tags | Multiple select | Flexible categorization |

---

## Recommended Views

### 1. All Contacts
- Grid view
- Sort: Name (A-Z)
- Show all records

### 2. Hot Leads
- Grid view
- Filter: Readiness_Score >= 80
- Sort: Readiness_Score (High to Low)

### 3. By Category
- Grid view
- Group by: Category
- Sort within groups: Name (A-Z)

### 4. By Partition
- Grid view
- Group by: Partition
- Sort within groups: Org (A-Z)

### 5. Recent Additions
- Grid view
- Filter: Added_Date is within the past 30 days
- Sort: Added_Date (Newest first)

### 6. Needs Follow-Up
- Grid view
- Filter: Next_Action is not empty
- Sort: Last_Contacted (Oldest first)

---

## Color Coding Suggestions

### Category Colors
- Prime Contractor: Blue
- Startup: Green
- Academic: Purple
- Government: Red
- Investor: Orange
- Other: Gray

### Priority Colors
- Critical: Red
- High: Orange
- Medium: Yellow
- Low: Gray

### Readiness Score Conditional Coloring
- 80-100: Green (Hot)
- 60-79: Yellow (Warm)
- 40-59: Orange (Developing)
- 0-39: Gray (Cold)

---

## Sample Test Records

Add these for testing:

| Name | Org | Role | Email | Category | Partition | Readiness | Notes |
|------|-----|------|-------|----------|-----------|-----------|-------|
| Jane Chen | Anduril | Director of BD | jane.chen@anduril.com | Startup | Industry | 85 | Hot lead - interested in autonomous systems partnership |
| Dr. Mike Johnson | MIT Lincoln Lab | Principal Researcher | mjohnson@ll.mit.edu | Academic | Air Force | 70 | Met at AUVSI, exploring tech transition opportunities |
| Col (Ret) Sarah Williams | Lockheed Martin Ventures | Investment Director | sarah.williams@lmco.com | Investor | OSD | 55 | Warm intro possible to Skunk Works programs |
