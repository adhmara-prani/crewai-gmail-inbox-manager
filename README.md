# Gmail Inbox Manager with CrewAI

An AI-powered email management system built with CrewAI that automates inbox organization, email prioritization, response drafting, and inbox maintenance using intelligent AI agents.

### Overview

Managing an overflowing inbox can be time-consuming. Important messages get buried, newsletters accumulate, and routine email management takes valuable time away from more meaningful work.

Gmail Automation with CrewAI addresses this problem through a team of AI agents that intelligently process and manage your Gmail inbox.

Using large language models and Gmail's _IMAP_ capabilities, the system analyzes incoming emails, determines their categories and priority levels, applies organizational rules, and generates contextual draft responses. It can also notify you about important messages through Slack and automatically clean up unnecessary emails.

The objective is simple: make email management more intelligent, organized, and efficient while keeping important conversations accessible.

### Key Features

Intelligent Email Classification
Automatically categorizes emails into newsletters, promotions, personal messages, and other relevant categories.
Analyzes email content and sender information to determine message relevance.
Assigns HIGH, MEDIUM, or LOW priority levels using predefined classification rules.
Automated Inbox Organization
Applies appropriate Gmail labels based on email categories.
Stars important messages according to their assigned priority.
Archives receipts and important documents instead of deleting them.
Maintains email thread context during processing.
Context-Aware Response Generation
Generates draft responses for important emails that require attention.
Uses the original email content to create relevant and contextual replies.
Saves responses as Gmail drafts for review before sending.
Slack Notifications
Sends Slack notifications when high-priority emails are identified.
Provides visibility into important inbox activity without requiring constant access to Gmail.
Intelligent Inbox Cleanup
Identifies outdated newsletters and promotional emails.
Applies category-specific deletion rules.
Preserves important messages and YouTube-related emails.
Automatically manages the Gmail trash.
How It Works

The application uses CrewAI to coordinate AI agents responsible for different aspects of email management.

The workflow combines AI-powered email analysis with rule-based actions to ensure that messages are categorized, prioritized, and handled consistently.

Email Processing Workflow
Email Retrieval: Connects to Gmail through IMAP and retrieves unread messages.
Content Analysis: AI agents analyze email content, sender information, and conversation context.
Classification: Emails are assigned categories and priority levels.
Inbox Organization: Gmail labels and stars are applied according to classification results.
Response Generation: Draft replies are generated for important emails that require a response.
Notifications: High-priority messages trigger Slack notifications.
Inbox Cleanup: Emails are archived, deleted, or preserved according to predefined management rules.
Getting Started
Prerequisites

Before installing the project, ensure you have:

Python installed.
A Gmail account with 2-Step Verification enabled.
A Gmail App Password.
An API key for your preferred LLM provider.
A Slack workspace and webhook URL (optional).
Installation

Clone the repository:

bash
git clone https://github.com/adhmara-prani/crewai-gmail-inbox-manager
cd crewai-gmail-inbox-manager

Create and activate a virtual environment:

bash
python -m venv .venv (or use uv package manager)

.venv\Scripts\activate

Install project dependencies:

bash
crewai install

Environment Configuration

Create a .env file in the root directory of the project.

Configure your preferred LLM provider and Gmail credentials:

env

### LLM Configuration

#### OpenAI (Recommended)

MODEL=openai/gpt-4o-mini
OPENAI_API_KEY=your_openai_api_key

#### Gemini

MODEL=gemini/gemini-2.0-flash

GEMINI_API_KEY=your_gemini_api_key

#### Ollama

MODEL=ollama/llama3-groq-tool-use

Gmail Configuration

EMAIL_ADDRESS=your_email@gmail.com
APP_PASSWORD=your_app_password

### Slack Notifications (Optional)

SLACK_WEBHOOK_URL=your_slack_webhook_url

The application supports multiple LLM providers, including OpenAI, Gemini, and Ollama. Ensure your selected model supports the tool-calling functionality required by the application.

Setting Up Gmail App Password

Gmail requires an App Password for applications connecting through IMAP when using this authentication approach.

Visit Google Account Settings.
Navigate to Security.
Enable 2-Step Verification if it is not already enabled.
Open App passwords.
Select Mail as the application.
Select Other (Custom name) as the device.
Enter Gmail CrewAI as the application name.
Generate the password.
Copy the generated 16-character password.
Add it to your .env file as APP_PASSWORD.

Note: Google App Passwords require 2-Step Verification and may not be available for certain account configurations.

Setting Up Slack Notifications

Slack integration is optional and can be configured using an Incoming Webhook.

Visit Slack API Applications.
Create a new application and select From scratch.
Name the application Gmail Notifications.
Select your Slack workspace.
Navigate to Incoming Webhooks.
Enable Incoming Webhooks.
Select Add New Webhook to Workspace.
Choose the channel where notifications should appear.
Authorize the application.
Copy the generated webhook URL.
Add the URL to your .env file as SLACK_WEBHOOK_URL.

Note: You must have permission to install applications in your Slack workspace.

Running the Application

Once installation and configuration are complete, start the application:

bash
crewai run

You will be prompted to specify how many emails should be processed. The default value is 5.

The system will then execute the email management workflow, including classification, prioritization, inbox organization, response drafting, Slack notifications, and cleanup.
