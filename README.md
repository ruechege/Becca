# Automated Incident Response System
## Production-Grade AI Workflow — Amani Consultancy Capstone

---

## Project Structure

Workflow 1: Automated_Incident_Response_System_copy
  - Hourly incident triage and post-mortem generation
  - Structured AI output with severity classification
  - Gmail escalation for High and Critical incidents
  - Ops Log governance append per run

Workflow 2: Incident_Error_Recovery
  - Error Trigger watching Workflow 1
  - Catches full workflow-level failures

Google Sheets:
  - Capstone_Incident_Logs_GoogleSheet
    - Tab 1: Incident Logs (source data + updates)
    - Tab 2: Ops Log (governance audit trail)

Google Docs:
  - Post-Mortem documents (one per incident, auto-generated)

---

## Environment Requirements

- n8n (self-hosted, v1.0+)
- Google Account with OAuth2 access to:
  - Google Sheets
  - Google Docs
  - Google Drive
  - Gmail
- Mistral Cloud API key
- OpenRouter API key

---

## Credentials Required

| Credential Name | Type |
|---|---|
| Google Sheets account | Google Sheets OAuth2 |
| Google Docs account | Google Docs OAuth2 |
| Google Drive OAuth2 | Google Drive OAuth2 |
| Gmail account | Gmail OAuth2 |
| Mistral Cloud account | Mistral Cloud API |
| OpenRouter account | OpenRouter API |

---

## Setup & Configuration

1. Import Workflow 1 JSON into n8n
2. Import Workflow 2 JSON into n8n
3. Reconnect all credentials to your own accounts
4. Create Google Sheet with two tabs:
   - Incident Logs: columns — Incident ID, Raw Logs, 
     Timestamp, Report Status, Google Doc Link, 
     Severity, Model Used
   - Ops Log: columns — run_timestamp, status, 
     incidents_processed, incidents_failed, 
     model_used, fallback_triggered, notes
5. Populate Incident Logs with pending incidents
6. In Workflow 1 settings, set Error Workflow 
   to Incident_Error_Recovery
7. Publish Workflow 2 first, then Workflow 1
8. Update all Google Sheets/Docs node URLs 
   to point to your own spreadsheet

---

## Usage Guide

The workflow runs automatically every hour.

Manual trigger: Open Workflow 1 in n8n and 
click "Execute Workflow"

To test escalation: ensure at least one incident
in the sheet has CRITICAL or HIGH severity keywords
in the Raw Logs column

To test idle run: set all Report Status values 
to "Processed" and trigger manually — 
Ops Log should record an idle entry

---

## Deployment Instructions

1. Ensure n8n instance is running and accessible
2. Both workflows must be published (active) 
   for the hourly trigger and error workflow 
   to fire automatically
3. Verify OAuth2 tokens are not expired before 
   first production run
4. Monitor Ops Log sheet after first run to 
   confirm governance rows are appending correctly

---

## Troubleshooting

**AI output is empty or malformed**
→ Check Mistral API key is valid and has quota
→ Verify Structured Output Parser schema matches 
  the example JSON format exactly

**Post-mortem docs all pointing to same document**
→ Verify Create Post-Mortem Doc operation is 
  set to "Create" not "Update"

**Severity Check not routing correctly**
→ Confirm OR condition between High and Critical
→ Verify expression references 
  $('Incident Commander AI').item.json.output.severity_score

**Ops Log not appending**
→ Confirm sheet tab is named exactly "Ops Log"
→ Confirm column headers match exactly

**Error Workflow not firing**
→ Confirm Workflow 2 is published before Workflow 1
→ Confirm Error Workflow is set in Workflow 1 
  settings, not inside a node

**Gmail not sending**
→ Confirm Gmail OAuth2 token is valid
→ Check severity routing — only High and Critical 
  trigger email
