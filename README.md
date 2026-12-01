# Automate real-time QuickBooks invoice sync to Google Sheets

Instantly mirror new and updated QuickBooks invoices into a Google Sheet in real time, using a webhook. A live backup and reporting log outside QuickBooks.

**Import this workflow:** [n8n.io template](https://n8n.io/workflows/7229-automate-real-time-quickbooks-invoice-sync-to-google-sheets/) · [workflow.json](workflow.json)  
**Built by [Intuz](https://www.intuz.com/n8n-workflow-automation-templates/)**, n8n Creator. Need it customized? [Talk to us](https://www.intuz.com/get-started/).

![Automate real-time QuickBooks invoice sync to Google Sheets workflow in the n8n editor](workflow-canvas.png)

This n8n template from Intuz provides a complete and automated solution for real-time financial reporting.

It instantly syncs new QuickBooks invoices to Google Sheets, using specific invoice data or keywords as triggers to ensure your financial records are always accurate and up-to-date.

It uses a webhook to capture every new or updated invoice and logs the essential details into a designated Google Sheet. Perfect for creating custom reports, data backups, or a real-time dashboard of your accounts receivable.

## Use Cases

- **Financial Reporting:** Create a simple, shareable Google Sheet for team members who don’t have QuickBooks access.
- **Data Backup:** Maintain a secure, independent log of all your invoices outside of the QuickBooks ecosystem.
- **Custom Dashboards:** Use the Google Sheet as a data source for tools like Google Data Studio or Grafana to build custom financial dashboards.
- **Auditing:** Easily track the history and status of all invoices in a simple, searchable spreadsheet format.

## How it Works

1. **Instant Webhook Trigger:** The workflow activates the moment an invoice is created or updated in QuickBooks. The QuickBooks webhook sends a notification to n8n, kicking off the process in real time.

2. **Fetch Full Invoice Details:** The initial webhook notification only contains the invoice ID. This node uses that ID to make a call back to the QuickBooks API and retrieve the complete invoice data, including customer name, due date, and more.

3. **Format Key Data:** A simple Code node cleans up the data fetched from QuickBooks. It extracts only the fields you need—ID, Domain, Customer Name, and Due Date—and structures them perfectly for the next step.

4. **Append or Update in Google Sheets:** The final node connects to your Google Sheet and uses the powerful “Append or Update” operation.
    - If the ID of the invoice doesn’t exist in the sheet, it adds a new row.
    - If the ID already exists, it updates the existing row with the latest information.

This ensures your Google Sheet is always a perfect mirror of your QuickBooks invoice data, preventing duplicates and keeping everything current.

## Setup Instructions

For this workflow to run successfully, follow these setup steps:

### 1. Credentials

- **QuickBooks:** Connect your QuickBooks account credentials to n8n.
- **Google:** Connect your Google account using OAuth2 credentials. Ensure the Google Sheets and Google Drive APIs are enabled.

### 2. QuickBooks Webhook Configuration

- Activate the workflow. Copy the Production URL from the Webhook node.
- In your Intuit Developer Portal, go to the webhooks section for your app.
- Paste the URL and subscribe to Invoice events (e.g., Create, Update).

### 3. Google Sheet Setup

- Create a Google Sheet for your invoice data.
- Crucially, create the following headers in the first row of your sheet:
  - ID
  - Domain
  - Customer Name
  - Due Date

### 4. Node Configuration

In the **Append or update row in sheet** node, select your Google Sheet document and the specific sheet name from the dropdown lists. The columns should map automatically if you’ve set up the headers correctly.

## FAQ

**Is this template free to use?**
Yes. It's an open-source n8n workflow published by Intuz — copy the workflow JSON from this repo and import it into your own n8n instance at no cost.

**Do I need a paid n8n plan to run this?**
No. It runs on n8n's free self-hosted Community Edition or on n8n Cloud. You'll need your own credentials for the services this workflow connects to, not a specific n8n pricing tier.

**Does this create invoices, or just track them?**
It only tracks them. The workflow listens for QuickBooks invoice webhooks (create/update) and mirrors key fields — ID, Domain, Customer Name, Due Date — into a Google Sheet. It doesn't create or modify invoices in QuickBooks.

## Related n8n templates from Intuz

- [Automate QuickBooks customers & sales receipts generation from a Google Sheet](https://github.com/Intuz-production/Automate-QuickBooks-Customer-Sales-Receipt-Creation)
- [Review contract risks and route approvals with Google Drive, OpenAI, and Gmail](https://github.com/Intuz-production/Legal-document-review-automation)
- [Sync new subscribers from Google Sheets to MailerLite without duplicates](https://github.com/Intuz-production/Sync-subscribers-to-MailerLite)

See all of Intuz's free n8n templates: https://www.intuz.com/n8n-workflow-automation-templates/

## About Intuz

<p align="center">
  <img alt="Intuz: your automation partner, one workflow at a time" src="https://github.com/user-attachments/assets/210f97fc-0fce-404a-b647-7dfe1302cd37" />
</p>

Intuz is a USA-based AI & workflow automation company with 16+ years of experience building custom AI-enabled workflow automations for SMBs and Enterprises, specializing in agentic AI, LLM integrations, and CRM/ERP sync across Healthcare, FinTech, eCommerce, Manufacturing, and Real Estate.

- [Free n8n workflow templates from Intuz](https://www.intuz.com/n8n-workflow-automation-templates/)
- [Intuz on n8n.io](https://n8n.io/creators/intuz/)
- [Workflow automation services](https://www.intuz.com/workflow-automation-services/)
- [AI consulting company](https://www.intuz.com/ai-transformation-services/)
- [Try n8n Cloud](https://n8n.partnerlinks.io/intuz)
- Email: [getstarted@intuz.com](mailto:getstarted@intuz.com)
- LinkedIn: [linkedin.com/company/intuz](https://www.linkedin.com/company/intuz/)

## Need a custom workflow?

[Talk to Intuz about a custom n8n or AI workflow](https://www.intuz.com/get-started/)
