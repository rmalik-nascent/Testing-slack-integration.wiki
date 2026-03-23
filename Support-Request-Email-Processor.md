Welcome to the Testing-slack-integration wiki!

# Support Request Email Processor

This Google Apps Script automatically processes support emails sent to a dedicated support inbox. It routes requests to Slack, optionally creates GitHub issues, and sends confirmation emails to the client.  

---

## Features

- ✅ Sends Slack notifications per client
- ✅ Sends confirmation emails to the sender  
- ✅ GitHub issue creation per client  
- ✅ Template parsing + fallback parsing works. 
- ✅ All client emails processed; system emails skipped.
- ✅ Attachments/images handled safely — can be sent in confirmation email or viewed via Gmail link.
- ✅ Slack and GitHub messages include clean description and original email link.
- ✅ Priority defaults to Medium if not provided.

---

## Email Template for Clients

Client: <Your Company Name>
Priority: <Low | Medium | High>

Description:
<Provide full details of your request, issue, or help needed here>

Attachments (optional):
<Attach files/images if needed>



**Subject line:**. must not be empty

**Example subjects:**  
- `REQUEST - Cannot access project`  
- `Request: Checkout issue`  

Attachments are optional. Clients can upload files to Google Drive and include a link if needed.

---

## Script Configuration

### Slack Webhooks

Each client can have a dedicated Slack webhook like:

```javascript
const WEBHOOKS = {
  humanise: PropertiesService.getScriptProperties().getProperty("WEBHOOK_HUMANOR"),
  default: PropertiesService.getScriptProperties().getProperty("WEBHOOK_DEFAULT")
};


The default webhook is used if no brand mapping is found.

GitHub Integration (Optional)

To enable GitHub issue creation:
const REPO_MAP = {
  humanor: { owner: "my-org", repo: "humanor-issues" },
  clientX: { owner: "my-org", repo: "clientX-issues" },
  default: { owner: "my-org", repo: "default-issues" }
};

Requires a GitHub Personal Access Token stored in Script Properties as GITHUB_TOKEN.

If REPO_MAP is empty, GitHub integration is disabled.

Email Handling & Workflow

* Email arrives in support inbox

* Script runs (time-driven trigger or manual execution)

* Only emails with REQUEST in the subject are processed

* Email body is normalized (trimming spaces, tabs, newlines)

* Client/brand is detected from the Brand field or sender domain

* Slack notification is sent with ticket info, description, and Gmail link

* Optional GitHub issue creation

* Confirmation email is sent to the client

* Email is labeled processed and marked as read


Best Practices

* Attachments are optional; clients should use Google Drive links instead

* Only unread emails with REQUEST are processed

* Script labels emails as processed after handling

* Missing fields are automatically filled with defaults

* Avoid using the support email as From in scripts to prevent loops




Flow Diagram - 

Client Email (REQUEST)
        |
        v
 Google Apps Script
        |
        +--> Slack Notification
        |
        +--> GitHub Issue
        |
        +--> Confirmation Email to Client
        |
     Email marked as processed


# Client Email Workflow

```

![Template Slack Flow-2026-03-23-194147](https://raw.githubusercontent.com/rmalik-nascent/Testing-slack-integration/refs/heads/main/Template%20Slack%20Flow-2026-03-23-194147.svg)

