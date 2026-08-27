# AI Job Alert Relevance Automation

An automated, multi-stage n8n workflow designed to ingest job listings, evaluate them against specific developer skill sets using an LLM, and deliver personalized email alerts for high-relevance matches.

## Features
* **Automated Ingestion:** Periodically fetches job listings via REST APIs.
* **Smart Filtering:** Implements deduplication and conditional filtering to prevent redundant processing of the same job postings.
* **LLM Evaluation Pipeline:** Integrates OpenRouter to dynamically evaluate job descriptions, generating a relevance classification and a match score based on technical skills.
* **Automated Delivery:** Triggers personalized Gmail alerts containing AI-generated match reasoning and direct application links for highly relevant opportunities.

## Tech Stack
* **Workflow Automation:** n8n, Webhooks
* **AI / LLMs:** OpenRouter, Large Language Models (LLMs)
* **Integrations:** REST APIs, Gmail API

## Setup Instructions
1. Download the `workflow.json` file from this repository.
2. In your n8n instance, click **Import from File** (or copy-paste the JSON) to load the workflow.
3. Configure your credentials for OpenRouter and Gmail within the respective n8n nodes.
4. Activate the workflow to begin scheduled ingestion.
