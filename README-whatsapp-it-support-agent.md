# WhatsApp IT Support Agent (n8n + Gemini)

**TCO | AI Automation Support**

An AI-powered WhatsApp IT support assistant built with n8n. It answers customers' IT questions using a live Google Doc as its knowledge base, logs every conversation in Google Sheets, and follows WhatsApp's 24-hour messaging rule automatically.

## What it does

When a customer sends a WhatsApp message:

1. The workflow receives the message.
2. It reads the company's knowledge from a Google Doc (services, prices, troubleshooting steps, FAQs).
3. An AI agent (Google Gemini) writes a helpful answer using only that knowledge.
4. The conversation is saved in Google Sheets.
5. A 24-hour window check decides how to reply:
   - **Inside 24 hours:** the AI answer is cleaned and sent as a normal message.
   - **Outside 24 hours:** a pre-approved WhatsApp template message is sent instead.

To change what the bot knows, just edit the Google Doc. No retraining and no code changes.

## Workflow overview

```
WhatsApp Trigger
      ↓
Google Docs (company's knowledge)
      ↓
Prepare Prompt (Code)
      ↓
AI Agent  ←  Google Gemini Chat Model + Simple Memory
      ↓
Date & Time
      ↓
Google Sheets (append or update)
      ↓
24-hour window check (Code)
      ↓
If
 ├─ true  → cleanAnswer (Code) → Send AI Agent's Answer (WhatsApp)
 └─ false → Send Pre-approved Template Message (WhatsApp)
```

![Workflow screenshot](workflow.png)

## Nodes explained

| Node | Purpose |
|---|---|
| **when message received** | WhatsApp trigger that starts the workflow for each incoming message |
| **company's knowledge** | Reads the live Google Doc with business information |
| **Prepare Prompt** | Combines today's date, the company knowledge and the customer's message into one prompt |
| **AI Agent** | Writes the reply using Gemini, following the IT support rules in its system message |
| **Google Gemini Chat Model** | The language model behind the agent |
| **Simple Memory** | Remembers recent messages per customer (keyed by phone number) |
| **Date & Time** | Adds the current date and time for logging |
| **Google Sheets** | Appends a new customer row or updates an existing one |
| **24-hour window check** | Checks whether the customer wrote within the last 24 hours |
| **If** | Routes to a normal reply or a template message |
| **cleanAnswer** | Converts AI formatting to WhatsApp-friendly text and trims the length |
| **Send AI Agent's Answer** | Sends the AI reply on WhatsApp |
| **Send Pre-approved Template Message** | Sends an approved template when free-form replies aren't allowed |

## Tools used

- [n8n](https://n8n.io) (workflow automation, hosted on Railway)
- WhatsApp Business Cloud API (Meta)
- Google Gemini API (free key from Google AI Studio)
- Google Docs (knowledge base)
- Google Sheets (conversation log)

## Prerequisites

- A Meta developer account with the **WhatsApp Cloud API** set up (the free test number works for learning)
- A **Google Doc** with your business knowledge
- A **Gemini API key** from [aistudio.google.com](https://aistudio.google.com)
- A **Google Sheet** with these headers in row 1:

| phone | name | last_message | ai_reply | last_contact |
|---|---|---|---|---|

## Setup

1. In n8n, create a new workflow and choose **Import from file**.
2. Select `whatsapp-it-support-agent.json`.
3. Add credentials for: WhatsApp Trigger, WhatsApp, Google Docs, Google Gemini, Google Sheets.
4. Paste your **Google Doc URL** in the `company's knowledge` node.
5. Select your Google Sheet and tab in the `Google Sheets` node.
6. Enter your **Phone Number ID** in both WhatsApp send nodes.
7. In Meta's developer dashboard, point the webhook to your n8n webhook URL.
8. Click **Execute workflow**, send a test message, then **Publish**.

## How the 24-hour rule works

WhatsApp only allows free-form replies within 24 hours of the customer's last message. After that, businesses must use a **pre-approved template**. This workflow checks the message time and chooses the correct path automatically, so replies don't fail.

The template node uses Meta's default `hello_world` template. Replace it with your own approved template for real use.

## Example Google Doc content

```
Company: TCO | AI Automation Support
Services: IT support, AI automation, workflows, cybersecurity consultancy
Support hours: Monday to Friday, 8am to 6pm

Common fixes:
- Wi-Fi not working: restart the router, wait 2 minutes, reconnect.
- Slow computer: restart, close unused apps, check storage space.
- Forgot password: use the official reset page. Never share your password with anyone.

If unsure: a technician will follow up.
```

## Security notes

- Never commit API keys, tokens or credentials to GitHub. The exported JSON has none; add your own after importing.
- Do not share screenshots that show customer phone numbers or messages.
- The agent is instructed never to ask customers for passwords.
- Keep your Google Doc free of private customer data.

## Limitations

- Answers are only as good as the Google Doc. Keep it clear and up to date.
- Non-text messages (images, voice notes) are not understood yet.
- Memory resets if n8n restarts, because it is stored in the workflow's memory.

## Future improvements

- Handle images and voice notes
- Add human handover to a technician
- Use persistent memory (Postgres)
- Create support tickets automatically
- Send daily reports of common questions

## What I learned

- How to connect WhatsApp, Google Docs, Google Sheets and an AI agent in n8n
- How to ground an AI assistant in business knowledge
- How WhatsApp's 24-hour messaging rules work
