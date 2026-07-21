# Autosave Attachments

An n8n workflow that watches a Gmail inbox for incoming emails with
attachments, automatically uploads those attachments to a specific Google
Drive folder, and posts a confirmation notification to Discord.

The workflow contains **two parallel, independent branches** — one built
for emails with a **single attachment**, and one built for emails with
**multiple attachments**.

---

## Branch 1 — Single Attachment

1. **Gmail Trigger** — Polls the inbox every minute for new emails.
2. **Get a message** — Fetches the full email (with attachments downloaded
   as binary data).
3. **Filter** — Only continues if the email actually has binary/attachment
   data (`Object.keys($binary).length > 0`).
4. **Upload file (Google Drive)** — Uploads the attachment
   (`attachment_0`) to the **PROJECTS** folder in Google Drive, named
   after the email's message ID.
5. **Discord** — Posts a message: *"Attachment successfully sent for an
   email `<subject>`"*.
