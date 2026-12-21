# WeAreSMS for Claude Code, Claude and Cursor

Connects an AI assistant to your WeAreSMS account, so you can ask in plain words: "how many credits have I
got?", "how did yesterday's campaign do?", "text my VIP list about the weekend sale".

It uses the hosted WeAreSMS MCP server, `https://api.wearesms.com/mcp`. You **sign in with WeAreSMS in your
browser** and click **Allow**: there is no API key to copy. You can see or remove connected apps at any time
from the WeAreSMS dashboard (Integrations → Connect Claude, ChatGPT or Gemini).

**Nothing is sent without your yes.** Every SMS, reply or campaign is previewed first (text, recipients,
credits, warnings), and only the previewed message can be sent. The assistant can't buy credits or change
billing, your team or verification.

## Claude Code (plugin)

The plugin adds the WeAreSMS connection and three playbooks in one install:

```
/plugin marketplace add WeAreSMS-YE/wearesms-claude-plugin
/plugin install wearesms@wearesms
```

Then run `/mcp`, choose **wearesms** and sign in with WeAreSMS in the browser.

| Playbook | Ask for it like this |
|---|---|
| `sms-campaign`: plan, check (UK rules) and send a campaign, preview first | "Send a text to my VIP list about Saturday's sale" |
| `reply-to-leads`: sort inbox replies and answer them one by one, each with your OK | "Go through today's SMS replies" |
| `daily-summary`: credits, campaign results, replies waiting, opt-outs | "Give me my WeAreSMS summary" |

### Without the plugin

```
claude mcp add --transport http wearesms https://api.wearesms.com/mcp
```

Add `--scope user` to have it in every project. Then sign in with `/mcp`.

## Claude (claude.ai and the desktop app)

1. Open **Settings → Connectors → Add custom connector**.
2. Name: `WeAreSMS`. URL: `https://api.wearesms.com/mcp`.
3. Click **Connect** and sign in with WeAreSMS.

The desktop app can also use the WeAreSMS extension (`wearesms.mcpb`, see the main README), which uses an API
key instead of browser sign-in.

## Cursor

Add this to `~/.cursor/mcp.json` (every project) or `.cursor/mcp.json` (one project):

```json
{
  "mcpServers": {
    "wearesms": { "url": "https://api.wearesms.com/mcp" }
  }
}
```

Open **Cursor Settings → MCP**, find **wearesms** and click **Login** (or **Connect**) to sign in with WeAreSMS.

## Good to know

- One credit is one SMS part per person; previews always show the exact credits.
- UK marketing texts must go only to people who agreed, say who they are from, include an opt-out line and
  go out between 8am and 9pm. The `check_message` tool and every preview flag problems.
