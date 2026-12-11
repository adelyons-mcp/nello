# Nello: Gemini CLI extension

Ask about the week, meltdown patterns, the last time something happened, and a summary for the doctor or IEP team.

Ask Gemini CLI about your own [Nello](https://mcp.adelyons.com/nello) data. Read-only: it can't change anything in
the app. By [Adelyons](https://adelyons.com/).

## Install

```bash
gemini extensions install https://github.com/adelyons-mcp/nello
```

## Connect

1. In the Nello app, open **Export & reports → Connect an AI assistant (web: Family and devices)** and tap Connect. You get an 8-character
   code that works once, for ten minutes.
2. In Gemini CLI, run `/mcp auth nello`. Your browser opens the authorize page; type the code.
3. Ask in plain words. Tools: `period_summary`, `meltdown_patterns`, `list_meltdowns`, `last_time`, `search_log`, `report_summary`, `log_meltdown`.

Disconnect any time from the same screen in the app. Some apps include this with their paid plan
or Pro; the app's Connect screen says so.

## Other assistants

The same server works in Claude, ChatGPT, the Gemini app and any MCP client: `https://mcp.adelyons.com/nello/mcp`.
Step-by-step setup: https://mcp.adelyons.com/nello#setup

## Privacy

Read-only access to your own data, only while a connection exists. The server keeps counts and
timings only, never your questions or the answers. Privacy policy: https://adelyons.com/privacy.html
· Support: dev@adelyons.com
