# AI Research Assistant Agent

## Project Overview
An AI Research Assistant Agent built in **n8n** that searches the web, reads webpages, and generates structured research reports with source URLs.

**Midterm Project — Option 4: AI Research Assistant Agent**

## Technologies Used
- **n8n:** AI Agent workflow automation
- **Google Gemini:** AI language model
- **SerpApi:** Google Search
- **HTTP Request Tool:** Reads webpage content
- **Simple Memory:** Remembers recent conversations

## How It Works
1. The user submits a research question.
2. The AI Agent uses Google Search to find information.
3. The HTTP Request Tool reads relevant webpages.
4. Gemini processes the information.
5. The agent generates a structured research report.

## Report Format
- Research Topic
- Summary
- Key Findings
- Conclusion
- Sources with URLs

## Testing
- Successfully tested Google Search and webpage reading.
- Generated a research report about AI in education.
- Checked source accuracy and identified partially supported claims.
- Tested hallucinations using an unverifiable worldwide statistic.
- Verified successful workflow execution in n8n.

## How to Run
1. Download `AI_Research_Agent_V2_GitHub_Safe.json`.
2. Import the workflow into n8n.
3. Configure your own Google Gemini and SerpApi API credentials.
4. Install the SerpApi community node if required.
5. Open the chat and ask a research question.

**Note:** API credentials are not included in the shared workflow.
