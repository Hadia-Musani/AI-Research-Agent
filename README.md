# AI Research Agent

An AI Research Agent built using **n8n, Google Gemini, Simple Memory, and SerpApi**.

## Project Overview
This AI Agent can answer user questions, remember recent conversations, and search Google for up-to-date information.

## Technologies Used
- **n8n:** Builds and automates the workflow.
- **Google Gemini:** Generates AI responses.
- **Simple Memory:** Remembers recent chat messages.
- **SerpApi:** Searches Google for information.

## Workflow
User Message → Chat Trigger → AI Agent → AI Response

The AI Agent is connected to Gemini, Simple Memory, and SerpApi.

## Testing
- Tested basic chatbot responses.
- Tested conversation memory.
- Successfully tested Google Search using SerpApi.

## How to Use
1. Download the workflow JSON file.
2. Import it into n8n.
3. Configure your own Gemini and SerpApi API credentials.
4. Test the workflow using the chat interface.
