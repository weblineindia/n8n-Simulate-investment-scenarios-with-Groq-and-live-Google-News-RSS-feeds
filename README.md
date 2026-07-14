## Quick Overview

This workflow receives investment inputs via a webhook, calculates projected returns and a risk profile, pulls matching Google News RSS headlines for market context, and uses Groq (LangChain agent) to generate a structured JSON analysis with three investment suggestions returned in the webhook response.

## How It Works

1. Receives a POST webhook request with investment principal, expected annual return rate, and time horizon.
2. Validates the inputs and immediately returns a JSON error response if the amount is below 1000, the rate is outside 0–50%, or the time horizon is under 1 year.
3. Calculates compound-growth projections (future value and profit) and assigns a Low, Medium, or High risk level based on the expected return.
4. Fetches Google News RSS results using a risk-specific query, sorts them by newest first, and keeps the top five headlines.
5. Sends the investment inputs, projections, risk level, and curated headlines to a Groq chat model to produce a strict JSON summary, realism insight, and exactly three investment suggestions (Low, Medium, and High risk).
6. Wraps the AI output together with the original inputs and projection details into a final JSON object and returns it to the webhook caller.

## Requirements to Use This Workflow

- **[n8n account (Self-hosted or Cloud)](https://n8n.partnerlinks.io/om1efg2qgvwi)**
- **Groq API** credentials for AI-powered investment analysis
- **Google News RSS** (public RSS feeds)
- A client or application capable of sending **POST webhook requests**
- Basic knowledge of webhook integrations and JSON payloads

## Setup

1. Activate the **Webhook** trigger and copy the test or production webhook URL into the application or client that will send the investment payload.
2. Add **Groq API** credentials for the Groq chat model used by the AI analysis step.
3. Ensure your webhook request body includes `principal`, `rate`, and `time` fields that match the workflow's validation rules and calculations.
4. Optionally edit the Google News RSS query URLs to match your preferred market keywords for each risk level.

## Need Help?

Need assistance implementing or extending this workflow? **WeblineIndia** can help you build reliable AI-powered investment and financial automation workflows.

Our team can help you:

- Customize this workflow for your investment or financial advisory platform.
- Integrate additional APIs, market data providers, and AI models.
- Build secure webhook-based automation and analytics pipelines.
- Develop scalable AI-powered financial monitoring and decision-support solutions.
- Optimize existing n8n workflows for better performance and reliability.

**Helpful Resources:**

- **Contact Us:** https://www.weblineindia.com/contact-us.html
- **n8n Automation Services:** https://www.weblineindia.com/n8n-automation/
- **Process Automation Solutions:** https://www.weblineindia.com/process-automation-solutions.html
- **Hire n8n Developers:** https://www.weblineindia.com/hire-n8n-developers/
