# 🚀 VibeCheck Mentor: An MCP-Powered Notion Assistant

A private AI Mentor that lives in your Notion. It turns bookmarks into a learning path using the Model Context Protocol (MCP).

## 🛠️ Setup Instructions

### 1. Notion Setup
- Create a database called `My Mentor`.
- Add properties: `Topic` (Title), `Link` (URL), `Mentor's Insight` (Text), `Vibe` (Select), `Action Item` (Checkbox), `Status` (Status).
- Create an internal integration at [developers.notion.com](https://developers.notion.com) and connect it to your page.

### 2. Claude Desktop Configuration
Add this to your `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "notion": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-notion"],
      "env": {
        "NOTION_API_KEY": "YOUR_NOTION_TOKEN_HERE"
      }
    }
  }
}