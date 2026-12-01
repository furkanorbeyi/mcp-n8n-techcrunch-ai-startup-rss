# techcrunch-ai-startup-rss — Apify Actor, MCP Server & n8n Template

Extract clean, structured JSON data from `https://techcrunch.com/category/artificial-intelligence/feed/` in seconds — with **zero headless browser overhead** (`xml-feed` engine) and **Pay-Per-Event** pricing (`$0.005` per item).

- **Live Apify Store Page:** https://apify.com/furkan_orbeyi/techcrunch-ai-startup-rss
- **Apify Actor ID:** `furkan_orbeyi/techcrunch-ai-startup-rss`
- **Compatible with:** Claude Desktop, Cursor, n8n, Make, Zapier, LangGraph, CrewAI

---

## 1. Connect to Claude / Cursor (MCP)
Add this block to your `claude_desktop_config.json` or Cursor MCP config:

```json
{
  "mcpServers": {
    "apify-techcrunch-ai-startup-rss": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "furkan_orbeyi/techcrunch-ai-startup-rss"
      ],
      "env": {
        "APIFY_TOKEN": "<YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

## 2. Import into n8n (1-Click)
Download `n8n-workflow.json` from this repository and import it directly into n8n (**Workflows → Import from File**). Set your `APIFY_TOKEN` environment variable and run.

## 3. Sample Live JSON Output
```json
{
  "title": "India leads Soket’s $27M round after VCs balked at its AI model ambitions",
  "link": "https://techcrunch.com/2026/12/01/india-leads-sokets-27m-round-after-vcs-doubted-its-ai-model-ambitions/",
  "updated": "Tue, 01 Dec 2026 08:30:00 +0000",
  "summary": "Soket AI is already in talks to raise more than $200 million as it aims to develop a trillion-parameter AI model in 2027.",
  "_sourceUrl": "https://techcrunch.com/category/artificial-intelligence/feed/",
  "_extractedAt": "2026-12-01T12:47:44.869Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~techcrunch-ai-startup-rss/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```
