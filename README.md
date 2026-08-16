# 🤖 Vexa — Autonomous AI Agent WhatsApp Bot

[![n8n Workflow](https://img.shields.io/badge/n8n-Workflow%20Automation-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white)](https://n8n.io)
[![Google Gemini API](https://img.shields.io/badge/Google%20Gemini-2.5%20Flash%20Lite-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)](https://aistudio.google.com)
[![Twilio WhatsApp](https://img.shields.io/badge/Twilio-WhatsApp%20API-F22F46?style=for-the-badge&logo=twilio&logoColor=white)](https://www.twilio.com)
[![Google Sheets](https://img.shields.io/badge/Google%20Sheets-Structured%20Database-34A853?style=for-the-badge&logo=googlesheets&logoColor=white)](https://workspace.google.com/products/sheets/)

> **Beyond standard chatbots:** An autonomous AI Agent built on **n8n** and powered by **Google Gemini 2.5 Flash Lite** that parses unstructured WhatsApp text messages, manages conversational context, autonomously triggers database tools, and appends clean, structured records directly into **Google Sheets**.

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Architecture & Workflow](#-architecture--workflow)
- [Node-by-Node Technical Breakdown](#-node-by-node-technical-breakdown)
- [Technical Roadblocks & Solutions](#-technical-roadblocks--solutions)
- [Proof of Work & Visual Evidence](#-proof-of-work--visual-evidence)
- [Prompt Engineering & Data Sanitization](#-prompt-engineering--data-sanitization)
- [Setup & Installation Guide](#-setup--installation-guide)
- [Future Roadmap: CRON Delivery System](#-future-roadmap-cron-delivery-system)
- [Repository Structure](#-repository-structure)
- [License & Acknowledgments](#-license--acknowledgments)

---

## 🌐 Overview

Traditional chatbots rely on static pattern matching or simple single-prompt completions. **Vexa** moves into **Autonomous Agentic Orchestration**:

1. **Ingests** incoming unstructured WhatsApp messages via **Twilio Webhooks**.
2. **Processes intent** using an **n8n AI Agent Node** bound with **Google Gemini 2.5 Flash Lite** and a **Simple Memory** conversational state.
3. **Autonomously decides** whether to execute general Q&A or invoke a database tool (**Google Sheets Tool**) to parse dates and task descriptions into structured entries.
4. **Responds dynamically** back to the user on WhatsApp via an **HTTP POST API request** to Twilio.

---

## ✨ Key Features

- **🧠 Agentic Intent Routing**: Automatically distinguishes between casual conversation/Q&A and actionable task creation requests.
- **🗓️ Entity Extraction**: Parses conversational text into structured database elements (e.g., `"Can you remind me on March 15 to Athul Birthday Party"` $\rightarrow$ `Date: March 15th`, `Reminder: Athul Birthday Party`).
- **💬 Persistent Conversational Memory**: Uses n8n's `Simple Memory` module to retain context across back-and-forth chat sessions.
- **⚡ Enterprise-Grade API Optimization**: Configured with Google AI Studio **Paid Tier 1** for **Gemini 2.5 Flash Lite**, granting 10,000 requests/day at sub-second response speeds with practically zero cost.
- **🧹 Data Sanitization**: Strict system prompt isolation ensures no conversational "fluff" pollutes structured database rows.
- **🔄 Proactive Automation Ready**: Designed to seamlessly interface with CRON triggers for automated daily reminder notifications.

---

## 🏗️ Architecture & Workflow

### Workflow Diagram (Mermaid)

```mermaid
flowchart LR
    subgraph WhatsApp Environment
        A["📱 User WhatsApp"]
    end

    subgraph Messaging Gateway
        B["⚡ Twilio Webhook"]
    end

    subgraph n8n Agentic Orchestrator
        C["📥 Webhook Node"]
        D["🤖 AI Agent Node"]
        E["🧠 Simple Memory"]
        F["✨ Gemini 2.5 Flash Lite"]
        G["📊 Google Sheets Tool"]
        H["📤 HTTP Request Node"]
    end

    subgraph Database
        I["📄 Google Sheets Database"]
    end

    A -->|"1. Incoming Text Message"| B
    B -->|"2. HTTP POST Ingestion"| C
    C -->|"3. User Message Payload"| D
    D <--->|"Context History"| E
    D <--->|"Agentic Reasoning & LLM Loop"| F
    D -->|"4. Tool Execution Trigger"| G
    G -->|"5. Append Structured Row"| I
    D -->|"6. Natural Language Reply Payload"| H
    H -->|"7. REST API Call"| B
    B -->|"8. WhatsApp Message Delivery"| A
```

---

## 🔍 Node-by-Node Technical Breakdown

| Node Name | Node Type | Purpose & Functionality |
|---|---|---|
| **Webhook** | `n8n-nodes-base.webhook` | Entry point. Receives HTTP POST payloads from Twilio when a WhatsApp message arrives. Extracts `From` (sender phone number) and `Body` (message content). |
| **AI Agent** | `@n8n/n8n-nodes-langchain.agent` | Central reasoning orchestrator. Evaluates conversation state, executes tool bindings, and determines response structure. |
| **Google Gemini Chat Model** | `@n8n/n8n-nodes-langchain.lmChatGoogleGemini` | Connects to `Gemini 2.5 Flash Lite` model via API Key. Provides high-speed inference and tool call generation. |
| **Simple Memory** | `@n8n/n8n-nodes-langchain.memorySimple` | Maintains session-based conversation context for natural multi-turn conversations. |
| **Append Row in Sheet** | `@n8n/n8n-nodes-langchain.toolGoogleSheets` | Dynamic tool bound to the AI Agent. Triggered when the agent detects a reminder creation task. Appends structured row to Google Sheets. |
| **HTTP Request** | `n8n-nodes-base.httpRequest` | Formats and transmits an authenticated POST request to Twilio's API endpoint (`https://api.twilio.com/2010-04-01/Accounts/{AccountSid}/Messages.json`) to reply to the WhatsApp user. |

---

## 💡 Technical Roadblocks & Solutions

### Challenge 1: Free-Tier API Rate Limits (HTTP 429 Errors)
* **Problem**: Agentic loops run iterative reasoning steps (input parsing $\rightarrow$ tool decision $\rightarrow$ execution $\rightarrow$ output formatting). Free-tier API rate limits were quickly exhausted, triggering `HTTP 429 Too Many Requests`.
* **Solution**: 
  1. Upgraded Google AI Studio project to **Paid Tier 1**.
  2. Standardized model on **Gemini 2.5 Flash Lite**.
  3. **Result**: Unlocked **10,000 Requests/Day (RPD)**, **4,000 Requests/Minute (RPM)**, and **4,000,000 Tokens/Minute (TPM)** with sub-second execution speeds and negligible cost.

### Challenge 2: LLM Data Sanitization & "Fluff" in Database Rows
* **Problem**: The LLM initially included conversational phrases (e.g., *"Sure, I can help with that!"*) inside the database columns intended strictly for clean data.
* **Solution**:
  1. Wrote explicit Markdown System Instructions for the AI Agent.
  2. Strictly decoupled the **Tool Execution Payload** (pure JSON extraction for Sheet columns) from the **Conversational Response Payload** (friendly text returned to WhatsApp).

---

## 🖼️ Proof of Work & Visual Evidence

Place the following image files into an `assets/` directory in the repository for full visual documentation:

### 1. n8n Agentic Workflow Canvas
![n8n Workflow Canvas](assets/n8n_workflow_architecture.png)
*Visual representation of the n8n canvas displaying Webhook ingestion, AI Agent reasoning core, Gemini 2.5 Flash Lite LLM integration, Simple Memory, Google Sheets tool, and Twilio HTTP POST response node.*

---

### 2. Conversational Q&A Demonstration
![Conversational Q&A](assets/whatsapp_conversational_qa.png)
*Demonstration of Vexa answering general technical questions ("Vexa what is mean by n8n automation") with contextual fluency via WhatsApp.*

---

### 3. Tool Execution & Intent Parsing Demonstration
![Tool Execution](assets/whatsapp_tool_execution.png)
*Demonstration of user requesting a task ("Can you remind me on March 15 to Athul Birthday Party") and Vexa extracting entities, invoking the Google Sheets tool, and confirming back to WhatsApp.*

---

### 4. Google AI Studio Rate Limit Dashboard
![Gemini API Rate Limits](assets/gemini_api_rate_limits.png)
*Google AI Studio metrics panel showing Paid Tier 1 configuration for Gemini 2.5 Flash Lite with capacity up to 10K RPD, 4K RPM, and 4M TPM.*

---

### 5. Google Sheets Database View
![Google Sheets Database](assets/google_sheets_database.png)
*Live Google Sheet database view displaying extracted columns (`Phone Number`, `Date`, `Reminder`, `Status`) cleanly populated with `Pending` status.*

---

## 📊 Database Schema (Google Sheets)

| Column Index | Column Name | Sample Value | Description |
|---|---|---|---|
| **A** | `Phone Number` | `whatsapp:+918078554759` | Unique identifier for user routing. |
| **B** | `Date` | `March 15th` | Extracted reminder/event date. |
| **C** | `Reminder` | `Athul Birthday Party` | Cleaned task description extracted from user text. |
| **D** | `Status` | `Pending` | Operational status (used by CRON system). |

---

## 📜 System Prompt & Data Isolation Strategy

```markdown
You are Vexa, an intelligent AI Assistant operating via WhatsApp.

### GUIDELINES:
1. When a user asks a general question, answer clearly, concisely, and helpfully.
2. When a user asks to save a reminder, event, task, or date:
   - Extract the DATE (e.g., "March 15th").
   - Extract the TASK/REMINDER description (e.g., "Athul Birthday Party").
   - Trigger the `Append row in sheet in Google Sheets` tool with:
     * Phone Number: {{ $json.From }}
     * Date: Extracted Date
     * Reminder: Extracted Task
     * Status: "Pending"
3. DO NOT output conversational filler inside tool input parameters. Keep tool arguments strictly formatted.
4. Always provide a friendly confirmation to the user after triggering the tool.
```

---

## 🚀 Setup & Installation Guide

### Prerequisites
- [n8n Workflow Automation Platform](https://n8n.io) (Cloud or Self-Hosted via Docker)
- [Twilio Account](https://www.twilio.com) with WhatsApp Sandbox enabled
- [Google AI Studio Account](https://aistudio.google.com) with Gemini API Key (Paid Tier 1 recommended)
- [Google Workspace / Sheets Account](https://workspace.google.com)

### Step 1: Clone Repository
```bash
git clone https://github.com/Anandhu362/Vexa-AI-Agent-Whatsapp-Bot.git
cd Vexa-AI-Agent-Whatsapp-Bot
```

### Step 2: Set Up Google Sheet Database
1. Create a new Google Sheet named `AI REMINDER`.
2. Set Row 1 headers:
   - `A1`: `Phone Number`
   - `B1`: `Date`
   - `C1`: `Reminder`
   - `D1`: `Status`

### Step 3: Configure n8n Workflow
1. Open your n8n Instance $\rightarrow$ **Workflows** $\rightarrow$ **Import from File**.
2. Upload `workflow_export.json` from this repository.
3. Configure Credentials:
   - **Google Gemini API**: Enter your Google AI Studio API key.
   - **Google Sheets OAuth2**: Connect your Google Account and select the `AI REMINDER` sheet.
   - **Twilio Accounts**: Set Account SID and Auth Token in the HTTP Request node.

### Step 4: Webhook Linking
1. Copy the **Production URL** from the n8n `Webhook` node.
2. Paste it into your **Twilio Console** under **WhatsApp Sandbox Settings** $\rightarrow$ *WHEN A MESSAGE COMES IN* (`POST`).

---

## 🔮 Future Roadmap: CRON Delivery System

The next development phase introduces an automated **Proactive Reminder Dispatcher**:

```mermaid
flowchart TD
    A["⏰ n8n CRON Trigger Node (Daily at 08:00 AM)"] --> B["🔍 Query Google Sheets Node"]
    B --> C{"Match Date == Today & Status == Pending?"}
    C -- "Yes" --> D["⚡ Format Reminder Payload"]
    D --> E["📤 HTTP Request Node to Twilio"]
    E --> F["📱 Dispatch WhatsApp Reminder to User"]
    F --> G["✏️ Update Status to 'Sent' in Google Sheets"]
    C -- "No" --> H["⏹️ End Execution"]
```

### Key Milestone Capabilities for Phase 2:
- **Daily Automated Queries**: Fetch rows where `Status == "Pending"` and `Date == Current_Date`.
- **Proactive Dispatch**: Send WhatsApp notification via Twilio without waiting for user prompt.
- **State Updating**: Automatically flip status to `"Completed"` or `"Sent"` to prevent duplicate messages.

---

## 📁 Repository Structure

```
Vexa-AI-Agent-Whatsapp-Bot/
├── README.md                   # Complete Project Documentation
├── workflow_export.json        # Exported n8n Workflow JSON Template
└── assets/                     # Visual Proof of Work Images
    ├── n8n_workflow_architecture.png
    ├── whatsapp_conversational_qa.png
    ├── whatsapp_tool_execution.png
    ├── gemini_api_rate_limits.png
    └── google_sheets_database.png
```

---

## 🤝 Contributing & License

Contributions, issue reports, and workflow enhancements are welcome! Feel free to fork this repository and submit a Pull Request.

Distributed under the MIT License. See `LICENSE` for details.

*Crafted by [Anandhu](https://github.com/Anandhu362)*
