# AI Automated Sales Calling Agent (n8n + Retell)

## Overview
This project is an AI-powered automated sales calling agent built using **n8n** and **Retell**.  
The agent is customized and trained according to company-specific requirements and handles outbound sales calls along with post-call automations.

## Key Capabilities
- Automated outbound sales calling
- Company-specific conversation flow
- Post-call status detection via webhook
- Identifies call outcomes such as:
  - Interested
  - Not Interested
  - Call Connected / Not Connected
- Triggers follow-up actions automatically based on call outcomes

## Automated Follow-Ups & Notifications
- Sends **customized email responses** to prospects who request more information
- Automatically sends **demo scheduling emails** with a **Calendly link** to prospects interested in a demo
- Sends follow-up emails to prospects who express interest in a sales call
- Pushes **interested prospect details** to the internal **Slack sales channel** to keep the sales team informed in real time

## How It Works
- Retell manages the AI voice agent and call execution
- n8n orchestrates the workflow logic and integrations
- Webhooks capture after-call events and intent signals
- Conditional logic determines the next steps such as emails, demos, or notifications

## Requirements
- n8n Cloud  
  **OR**
- Self-hosted n8n connected via **ngrok** (for webhook exposure)
- Active **Retell subscription**
- Email service (SMTP or API-based)
- Slack workspace with incoming webhook enabled (optional)

## Setup Instructions
1. Download the workflow JSON file
2. Import it into n8n
3. Configure Retell credentials and webhook URLs
4. Configure email and Slack integrations
5. Activate the workflow
6. Start making automated sales calls

## Additional Notes
- All configurations are already completed in the workflow
- The workflow may appear large due to pre-configured logic and integrations
- The Retell agent prompt used for call outcome detection can be provided if required

## Use Case
Designed to help sales teams automate outbound calling, streamline follow-ups, and ensure internal sales teams stay updated without manual intervention.
