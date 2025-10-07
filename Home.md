# Welcome to the 2025-Microsoft-Teams-AI-Assistant wiki!


## Project Description

TeamsAI Planner is a lightweight Microsoft Teams bot that helps groups stay organized with just two main features:

### Shared Calendar 
– add events directly from chat commands

### Reminders 
– schedule reminders for upcoming deadlines or events
https://elizabethtown.webhook.office.com/webhookb2/fb11fa2e-f658-4830-aa47-fface2cd4bbd@1d884f12-a0d7-42f0-8b15-3a91c853bcb5/IncomingWebhook/b89032bae71e4d919f5159a804f2097a/9f0756d0-2fad-4999-8996-9b676f0f055d/V2kVmdEPzd7Z0oLGr5k8S6QaYaAXEU6LPvsJByn45npN41

The goal is to keep the app simple, useful, and easy to deploy in a school or team environment.

## Required Features

### Calendar Integration:

Add events via natural language commands in Teams

Post confirmation cards with links to created events

Optional daily or weekly digest of upcoming events

### Reminders:

Set reminders for tasks or events

Get notifications in Teams via DM or channel

Snooze or mark tasks as done directly from the reminder card

## Planned Technology Solutions
### 1. Calendar Integration

Chosen Solution: Microsoft Graph API (Calendars.ReadWrite + Group.ReadWrite.All)

Reason: Works natively with Teams and Microsoft 365 calendars

Alternatives Considered: Google Calendar API (requires external account linking)

### 2. Reminders

Chosen Solution:

Bot Framework (Teams Toolkit) for message handling and Adaptive Cards

Azure Functions or a lightweight job scheduler (e.g., BullMQ with Redis) for sending reminders

Alternatives Considered: Power Automate Flows for simple reminders but limited customization

### 3. Natural Language Parsing

Chosen Solution: chrono-node for date/time parsing

Alternatives Considered: Azure Cognitive Services (overkill for simple parsing)

### 4. Storage

Chosen Solution: Small Postgres database for events and reminders

Alternatives Considered: Azure Table Storage for lower cost but less querying flexibility

### Alternative Options

Slack Bot: Good for Slack teams but no native Teams integration

Full AI Assistant: Adds summaries and advanced features but increases complexity
