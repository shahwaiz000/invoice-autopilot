# n8n workflows

The 4 workflows of Invoice & Payment Autopilot, exported from n8n.

| File | Workflow | Trigger |
|---|---|---|
| `01-invoice-email-reader.json` | Invoice Email Reader | New Gmail message with a PDF |
| `02-invoice-decision.json` | Invoice Decision | Approve / Reject webhook |
| `03-approval-reminders.json` | Approval Reminders | Daily, 9:00 |
| `04-weekly-payment-plan.json` | Weekly Payment Plan | Sundays, 8:00 |

## Setup

1. In n8n, choose **Import from file** and import the 4 files.
2. Connect your own **Gmail**, **Google Sheets** and **Google Gemini** accounts in each node (logins are not included in the files).
3. Replace `YOUR_GOOGLE_SHEET_ID` with your Invoice Register sheet, and `your-ap-inbox@example.com` with your accounts payable inbox.
4. Activate the workflows.
