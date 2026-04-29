# telegram-n8n-bot-
AI-Powered RSS News Digest (n8n + Ollama)
This project is an automated news processing pipeline that fetches updates via RSS, processes them using a local LLM, and sends a curated summary to Telegram.

How it Works
Trigger: Runs on a custom schedule or manual execution.
Data Fetching: Pulls latest articles from an RSS feed.
Processing: Uses an Execute Command node to interact with the system and a Basic LLM Chain connected to a local Ollama Model to summarize or analyze the content.
Delivery: Merges the data and sends a clean notification via Telegram.

Tech Stack
n8n: Workflow orchestration.
Ollama: Local LLM hosting.
Telegram API: For notifications.
RSS: Data source.
