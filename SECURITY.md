# Security

## Reporting a vulnerability

Please email **contact@paraloncloud.com** with what you found and how to reproduce it. Do not
open a public issue for a vulnerability. We answer within two business days.

## What this plugin runs

The skills are instructions; the code that acts is the ParalonCloud MCP server that
`plugins/paraloncloud/.mcp.json` declares, hosted by ParalonCloud at `https://paraloncloud.com/mcp`.
Nothing runs on your machine. Each request carries your API key in its `Authorization` header;
the server keeps no session and no key. Its source is
[ParalonCloud/paralon-mcp](https://github.com/ParalonCloud/paralon-mcp).
