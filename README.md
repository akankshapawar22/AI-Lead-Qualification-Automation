# AI-Powered Sales Lead Qualification Automation (n8n + Gemini + Google Sheets)

A beginner-friendly, free-tier automation project built with **n8n Community Edition**, **Google Gemini API**, **Google Sheets**, and **JavaScript**.

It reads incoming customer enquiries from a Google Sheet, classifies each lead as **Hot**, **Warm**, or **Cold** using Gemini AI with structured JSON output, drafts a personalized follow-up email **for human review** (never sent automatically), and updates the matching row while skipping already processed leads.

---

## Project Structure

```text
AI-Lead-Qualification-Automation/
├── workflow/
│   └── ai-sales-lead-qualification.json   # Importable n8n workflow
├── sample_leads.csv                       # 10 fictional sample customer enquiries
├── .gitignore
└── README.md
```

---

## Architecture

```mermaid
flowchart LR
    A[Manual Trigger] --> B[Google Sheets: Read Leads]
    B --> C{Unprocessed &<br/>Lead ID not empty?}
    C -- No --> D[Skip / Stop]
    C -- Yes --> E[Code: Prepare Gemini<br/>Structured JSON Request]
    E --> F[HTTP Request: Google Gemini API<br/>Rate-limited + Retries]
    F --> G[Code: Parse, Validate<br/>& Handle Errors]
    G --> H[Google Sheets: Update Row<br/>by Lead ID]
```

### Why this design works well
- **No hardcoded secrets:** API keys and Google OAuth tokens live encrypted inside n8n Credentials.
- **Duplicate prevention (idempotency):** Only rows where `Lead ID` is non-empty and `Processing Status` is not `Processed` are sent to Gemini.
- **Structured JSON enforcement:** Uses Gemini's `responseMimeType: "application/json"` and `responseSchema` so the AI always returns `lead_category`, `reason`, and `follow_up_email`.
- **Safe email handling:** Drafts are saved in Google Sheets for human review. No emails are sent automatically.
- **Rate-limit friendly:** Requests are batched 1 at a time with a 4.5-second interval plus automatic retries (3 tries, 5-second delay) to stay inside the Gemini free tier.
- **Fault-tolerant error handling:** If one lead fails due to an API or parsing error, that row is marked `Error` with the message, and the rest of the batch continues normally.

---

## Google Sheet Schema

Create a Google Sheet with a tab named **`Leads`** and import [`sample_leads.csv`](sample_leads.csv). It uses these exact columns:

| Column | Filled By | Description |
| --- | --- | --- |
| `Lead ID` | Input | Unique row identifier (e.g., `L-1001`) |
| `Name` | Input | Prospect's full name |
| `Email` | Input | Prospect's email address |
| `Company` | Input | Prospect's company name |
| `Customer Enquiry` | Input | Raw message or enquiry |
| `Budget` | Input | Stated budget (if any) |
| `Timeline` | Input | Expected start / purchase timeline |
| `Lead Category` | Automation | `Hot`, `Warm`, `Cold` (or `Unclassified` on error) |
| `Reason` | Automation | Short explanation of the classification (or error detail) |
| `Follow-up Email Draft` | Automation | Personalized email draft for human review |
| `Processing Status` | Automation | `Processed` or `Error` |

### Lead Classification Rules
- **Hot:** Strong purchase intent, clear budget, and urgent requirement.
- **Warm:** Interested, but requires more information, internal discussion, or has a longer timeline.
- **Cold:** Low or uncertain purchase intent, no active project, or no budget/timeline.

---

## Windows Setup (Prerequisites & Running n8n)

### 1. Prerequisites
- **Node.js >= 24.0.0** (this machine was upgraded to Node.js `v24.22.3` via `winget`)
- **n8n Community Edition** installed globally via npm

> **PowerShell tip:** If Windows blocks `npm` or `n8n` with a `PSSecurityException` (`running scripts is disabled`), use `npm.cmd` and `n8n.cmd` instead of `npm` and `n8n`.

### 2. Start n8n Locally
Open PowerShell and run:

```powershell
n8n.cmd start
```

Keep that terminal window open while using n8n, then open your browser to:

```text
http://localhost:5678
```

On first launch, create your free local n8n owner account (stored locally on your PC).

---

## Manual Credential Configuration

### A. Google Gemini API Key (Free Tier)
1. Go to [Google AI Studio](https://aistudio.google.com/) and sign in with your Google account.
2. Click **Get API key** -> **Create API key** (free tier requires no billing card for Flash models).
3. Copy the API key (keep it private — never commit it to Git or paste it into workflow JSON).
4. Check which Flash model is enabled on your key (default in this workflow: `gemini-3.5-flash-lite`).
5. In n8n, go to **Credentials** -> **Create Credential** -> search **Header Auth**:
   - **Credential Name:** `Gemini API Key (Header Auth)`
   - **Name:** `x-goog-api-key`
   - **Value:** *(paste your Gemini API key)*
6. Click **Save**.

> **Note:** On the Gemini free tier, prompts may be used by Google to improve models. Only use fictional/sample leads (like `sample_leads.csv`), not real confidential customer data.

### B. Google Sheets OAuth2 Credential
1. Go to [Google Cloud Console](https://console.cloud.google.com/) and create a new project (e.g., `n8n-lead-qualification`).
2. Go to **APIs & Services** -> **Library**, and enable:
   - **Google Sheets API**
   - **Google Drive API** (helps n8n list spreadsheets)
3. Go to **APIs & Services** -> **OAuth consent screen**:
   - Choose **External** -> fill in App name + your email -> Save.
   - Under **Test users** (or Audience), add your own Google email address.
4. Go to **APIs & Services** -> **Credentials** -> **Create Credentials** -> **OAuth client ID**:
   - Application type: **Web application**
   - Authorized redirect URI: copy the exact **OAuth Redirect URL** shown in n8n's Google Sheets OAuth2 credential screen (typically `http://localhost:5678/rest/oauth2-credential/callback`).
5. Copy the **Client ID** and **Client Secret**.
6. In n8n, go to **Credentials** -> **Create Credential** -> **Google Sheets OAuth2 API**:
   - **Credential Name:** `Google Sheets Account`
   - Paste your **Client ID** and **Client Secret**
   - Click **Sign in with Google**, select your test-user account, click **Continue** (past the "unverified app" warning since it is your own app), and allow access.

---

## Import & Configure the Workflow

1. Create a new Google Sheet, rename the bottom tab from `Sheet1` to **`Leads`**.
2. Go to **File -> Import -> Upload** and upload `sample_leads.csv` (select **Replace current sheet**).
3. Copy your **Spreadsheet ID** from the Google Sheet URL:
   ```text
   https://docs.google.com/spreadsheets/d/THIS_PART_IS_YOUR_SPREADSHEET_ID/edit
   ```
4. In n8n, click **Create Workflow** -> **... (menu)** -> **Import from File** -> select `workflow/ai-sales-lead-qualification.json`.
5. Update these 3 nodes:
   - **Google Sheets - Read Leads:** Select `Google Sheets Account` credential and paste your Spreadsheet ID.
   - **HTTP - Classify with Gemini AI:** Select `Gemini API Key (Header Auth)` credential.
   - **Google Sheets - Update Lead Row:** Select `Google Sheets Account` credential and paste your Spreadsheet ID.
6. Click **Save**.

---

## Testing Guide

1. **Test 1 — First Run (Qualify all 10 leads):**
   - Click **Test workflow** / **Execute workflow** in n8n.
   - It takes ~45–60 seconds (4.5s delay between calls to respect Gemini free-tier RPM limits).
   - Check Google Sheets: every row should now have `Lead Category` (`Hot` / `Warm` / `Cold`), `Reason`, `Follow-up Email Draft`, and `Processing Status = Processed`.
   - Expected rough distribution:
     - **Hot:** `L-1001`, `L-1004`, `L-1007`, `L-1009`
     - **Warm:** `L-1002`, `L-1005`, `L-1008`
     - **Cold:** `L-1003`, `L-1006`, `L-1010`
2. **Test 2 — Duplicate Prevention:**
   - Run the workflow a **second time** without changing the sheet.
   - Open the **Filter - Unprocessed Leads Only** node: **0 items** should go down the `true` branch, **10 items** should go down `false`, and Gemini is called **0 times**.
3. **Test 3 — New Lead Arrival:**
   - Add one new row `L-1011` with an empty `Processing Status`, and run the workflow again.
   - Only `L-1011` should be processed.
4. **Test 4 — Error Handling (Optional):**
   - Temporarily paste a dummy value into a test credential or trigger a bad URL, run 1 test lead, and verify the row is marked `Processing Status = Error` with a clear `API Error:` message instead of crashing the workflow. Remember to restore your credential afterwards!

---

## Troubleshooting

| Issue | Fix |
| --- | --- |
| `npm.ps1` / `n8n.ps1` cannot be loaded | Use `npm.cmd` and `n8n.cmd` in PowerShell. |
| Gemini `404 Model not found` | Open Google AI Studio to confirm the active Flash model ID and update the URL inside **HTTP - Classify with Gemini AI**. |
| Gemini `429 Too Many Requests` | Increase `batchInterval` (e.g., `6000`–`10000` ms) in the HTTP Request node's Batching option. |
| Google OAuth `redirect_uri_mismatch` | Make sure the Redirect URI in Google Cloud Console matches n8n's exact callback URL (`http://localhost:5678/rest/oauth2-credential/callback`). |
| Google Sheets row not updating | Verify the tab is named `Leads`, column headers match exactly (case-sensitive), and `Lead ID` values are unique. |

---

## 2–5 Minute Internship Interview Demo Script

1. **Problem (20s):** "Sales teams waste hours manually reading inbound enquiries and writing repetitive first replies. I built a free, local AI workflow in n8n to automate qualification while keeping a human in the loop before any email is sent."
2. **Show the Google Sheet (30s):** Point out the 10 sample enquiries with varying budgets/timelines and blank output columns (`Lead Category`, `Reason`, `Follow-up Email Draft`, `Processing Status`).
3. **Walk the n8n Canvas (60s):** Highlight the 6 nodes and sticky notes — reading sheets, filtering out processed rows for idempotency, building a strict JSON schema prompt in JavaScript, calling Gemini via Header Auth (no hardcoded keys) with rate-limit batching, safely parsing/catching errors, and updating rows by `Lead ID`.
4. **Live Run + Results (90s):** Execute the workflow, show the updated sheet with Hot/Warm/Cold categories, reasoning, and personalized email drafts ready for review.
5. **Prove Reliability (40s):** Re-run the workflow immediately to show **0 leads reprocessed** (saving API quota and preventing duplicates).
