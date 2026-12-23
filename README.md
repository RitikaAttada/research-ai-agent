# n8n Multi-Source AI Research Agent

A tool-using AI research agent built with self-hosted **n8n** and **Google Gemini** (`models/gemini-3.8-flash`). Given any research topic in natural language, the agent is instructed not to rely solely on pre-trained memory—instead, it autonomously queries three live public APIs (**Wikipedia**, **Hacker News**, and **GitHub**), cross-references their data, and synthesizes a detailed, comparative explanation.

## How It Works

1. **Chat Trigger (`When chat message received`):** Captures user research queries inside n8n's built-in chat interface.
2. **AI Agent (`Tools Agent`):** Powered by **Google Gemini** (`models/gemini-3.8-flash`) and **Simple Memory** (`contextWindowLength: 7`) to maintain short-term conversation context across follow-up questions.
3. **Tool 1 — `use_wiki` (HTTP Request Tool):** Queries the Wikipedia REST Search API (`en.wikipedia.org/w/rest.php/v1/search/page`) for core definitions and encyclopedic context.
4. **Tool 2 — `use_hacker_news_algolia` (HTTP Request Tool):** Queries the Hacker News Algolia Search API (`hn.algolia.com/api/v1/search`) for developer discussions, news, and community sentiment.
5. **Tool 3 — `use_github_public_search` (HTTP Request Tool):** Queries the GitHub Search API (`https://github.com`) sorted by stars to surface popular open-source repositories and ecosystem activity.

## Tech Stack

* **Orchestration:** n8n (Self-Hosted via Docker)
* **LLM:** Google Gemini API (`models/gemini-3.8-flash` via Google AI Studio)
* **External Data Sources (No API Keys Required):**
  * Wikipedia REST API
  * Hacker News Algolia Search API
  * GitHub Public Search API

## Setup & Usage

1. **Run self-hosted n8n** using Docker:
   ```bash
   docker volume create n8n_data
   docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
   ```
2. **Import the workflow:**
   * Open `http://localhost:5678` and create a new workflow.
   * Click the **`...`** menu in the top-right corner → **Import from File** → select `research-agent.json`.
3. **Add your Gemini API key:**
   * Open the **Google Gemini Chat Model** node, create a new credential, and paste a free API key from [Google AI Studio](https://google.com).
4. **Test the agent:**
   * Click **Open Chat** at the bottom of the canvas and ask:
     > *"Research Model Context Protocol (MCP) and compare what Wikipedia, Hacker News, and GitHub show for it."*
