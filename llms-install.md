# Installing the Hackbait MCP server

Hackbait is a hosted remote MCP server. Nothing needs to be cloned, built, or run locally.

1. Add a remote server named `hackbait` with URL `https://api.hackbait.com/mcp` using Streamable HTTP (in Cline: `"type": "streamableHttp"`).
2. The first time a tool runs, the server answers 401 and the client starts OAuth sign-in. The user approves the connection on a Hackbait page.
3. If the client can't do OAuth, the user can create an API key at https://hackbait.com/developers and the client sends it as `Authorization: Bearer <key>`. Read it from an environment variable; never write the key into a file in the repository.

Tools: `surface_scan` (url), `vulnerability_scan` (url, optional webhook_url) and `get_scan_job` (job_id). The two scan tools spend prepaid credits, so confirm with the user before running one. Scan only sites the user owns or is allowed to test.
