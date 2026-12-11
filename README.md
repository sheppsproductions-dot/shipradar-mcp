# ShipRadar MCP

A free, read-only [MCP](https://modelcontextprotocol.io) server for [ShipRadar](https://shipradarai.com), a hand-checked directory of AI tools for non-technical people.

Add it to Claude, ChatGPT or Cursor and ask things like "what AI tool should I use to remove background noise from a podcast" or "what's a good free AI dictation app" — you get ShipRadar's picks, with a plain-words description, a real price, platforms, and a link to read more, instead of having to open the site yourself.

- **URL:** `https://shipradarai.com/api/mcp`
- **Transport:** Streamable HTTP, stateless JSON-RPC
- **Auth:** none. No sign-in, no API key.
- **Data:** read-only. The server never writes or changes anything on your account or ours.

## The 2 tools

### `find_ai_tool`

Pick an AI tool for a task. Arguments:

| Name | Required | What it is |
|---|---|---|
| `task` | yes | What the person wants to do, in plain words. e.g. "make a logo", "take meeting notes" |
| `budget` | no | `"free"` for free/free-to-try only, `"paid"` for anything, or a monthly dollar amount like `"20"` |
| `platform` | no | Where it must work: `web`, `iphone`, `android`, `mac` or `windows` |

### `get_guide`

Get a ShipRadar opinion guide or "best of" list on a topic. Arguments:

| Name | Required | What it is |
|---|---|---|
| `topic` | yes | The topic or question, in plain words. e.g. "best AI chatbot" |

## A real example

Request:

```json
{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"find_ai_tool","arguments":{"task":"remove background noise from a podcast","budget":"free"}}}
```

Answer (shortened; full JSON has 5 results, this shows the top one), read live from `https://shipradarai.com/api/mcp` on **December 11, 2026**:

```json
{
  "query": {"task": "remove background noise from a podcast", "budget": "free", "platform": null},
  "matched_task": {"label": "Make a podcast or audio show", "url": "https://shipradarai.com/do/make-a-podcast"},
  "results": [
    {
      "name": "Adobe Podcast",
      "what_it_is": "Adobe's browser tools for spoken audio. Enhance Speech takes a voice recording made in a noisy or echoey room and makes it sound close to a studio recording, in one click. ...",
      "best_for": "Rescuing a voice recording made in a noisy or echoey room, from a podcast episode to a class video, without learning audio software.",
      "watch_out": "Without paying, you can only clean audio files, up to 30 minutes and 500 MB each and 1 hour a day in total. ...",
      "price": "Free plan · from $19.99/month",
      "works_on": ["Web"],
      "last_checked": "2026-11-10",
      "shipradar_url": "https://shipradarai.com/tool/adobe-podcast",
      "official_site": "https://podcast.adobe.com"
    }
  ],
  "note": "Ranked by ShipRadar: hand-checked tags, beginner-friendliness, quality and trending. Rankings are not paid."
}
```

## Add it to Claude

(Steps read from [Claude's own connector docs](https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp) on Dec 11, 2026.)

**Pro or Max plan (individual account):**
1. Go to [claude.ai/customize/connectors](https://claude.ai/customize/connectors) (Settings > Connectors).
2. Click **+ Add**, then **Add custom connector**.
3. Enter the URL `https://shipradarai.com/api/mcp` and click **Continue**.
4. Under **Sign-in method**, leave it as **No sign-in** (Claude should detect this automatically).
5. Click **Add**.
6. In a chat, click the **+** button, then **Connectors**, and turn ShipRadar on for that conversation.

**Team or Enterprise plan:** an Owner or Primary Owner adds it first under Organization settings > Connectors (same URL, "Web" custom connector, no sign-in), then each member turns it on under Customize > Connectors.

## Add it to ChatGPT

(Steps read from [OpenAI's own help center](https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt) and current ChatGPT settings on Dec 11, 2026. Custom connectors need a Plus, Pro, Business, Enterprise or Edu plan.)

1. In ChatGPT on the web, go to **Settings > Apps & Connectors > Advanced settings**.
2. Turn on **Developer mode**.
3. Back in **Settings > Apps & Connectors**, click **Create** (or **Add connector**).
4. Enter a name ("ShipRadar") and the URL `https://shipradarai.com/api/mcp`.
5. Set authentication to **No authentication**.
6. Save, then turn the connector on in a chat from the **+** menu under **Connectors** (or ask ChatGPT to use it).

## Add it to Cursor

(Steps read from [Cursor's own MCP docs](https://cursor.com/docs/context/mcp) on Dec 11, 2026.)

Create or edit `.cursor/mcp.json` in your project (or `~/.cursor/mcp.json` to make it available in every project) and add:

```json
{
  "mcpServers": {
    "shipradar": {
      "url": "https://shipradarai.com/api/mcp"
    }
  }
}
```

Cursor picks it up automatically; open the MCP panel from the Customize page to confirm it's connected, or just ask the agent a question like "use shipradar to find an AI tool for writing emails".

## About ShipRadar

[ShipRadar](https://shipradarai.com) is an independent, always-fresh directory of AI tools, written in plain English for regular people, not developers. Every price, feature and verdict is checked against a real, named source; nothing is invented. See [shipradarai.com/privacy](https://shipradarai.com/privacy) for the privacy policy (this MCP server stores no personal data and sets no cookies).

## License

MIT — see [LICENSE](LICENSE).
