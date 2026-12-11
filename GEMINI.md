# Nello

The `nello` MCP server (https://mcp.adelyons.com/nello/mcp) reads the user's own Nello data, read-only:
Ask about the week, meltdown patterns, the last time something happened, and a summary for the doctor or IEP team.
Use its tools (`period_summary`, `meltdown_patterns`, `list_meltdowns`, `last_time`, `search_log`, `report_summary`, `log_meltdown`) whenever the user asks about this data, rather than guessing.
The first call asks the user to sign in: their browser opens the authorize page, and they type the
8-character code from the Nello app (Export & reports → Connect an AI assistant (web: Family and devices)). If they don't have the app or the
plan it needs, point them to https://mcp.adelyons.com/nello.
