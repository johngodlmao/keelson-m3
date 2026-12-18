# Keelson: Infor M3 MCP server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-johngodlmao-keelson-m3-2fb3616c/badge.svg)](https://www.tensorblock.co/mcp/servers/github-johngodlmao-keelson-m3-2fb3616c)

Keelson is a hosted, read-only [MCP](https://modelcontextprotocol.io) server for **Infor M3 CloudSuite**. Connect Claude, ChatGPT, or any AI tool that accepts a custom MCP server, and ask in plain English about M3, ION and MEC. Each person signs in with their own Infor account, so M3's security decides what they see.

**Website:** https://keelsonm3.com · **Pricing:** US$49 per person per month, 7-day free trial · **MCP Registry:** `au.com.groundworkit/keelson`

> This repository holds documentation and example configuration only. Keelson is a hosted service; its code is not open source.

## What it can read

| Area | Tools |
|---|---|
| M3 MI APIs | `m3_query`, `m3_query_batch`, `m3_fetch_page`, `m3_describe_transaction`, `m3_list_programs`, `m3_list_transactions`, `m3_list_stored_responses`, `m3_ping` |
| Order trace (M3 + ION in one call) | `m3_order_trace` |
| ION | `ion_track_messages`, `ion_message_facets`, `ion_message_payload`, `ion_error_messages`, `ion_error_message`, `ion_list_config`, `ion_get_config`, `ion_list_scripts`, `ion_get_script`, `ion_workflow_interfaces`, `ion_workflow_instance`, `ion_get` (other ION API paths, GET only), `ion_ping` |
| IEC/MEC | `mec_list_mappings`, `mec_get_mapping`, `mec_list_channels`, `mec_read_agreements`, `mec_read_admin`, `mec_track_messages`, `mec_ping` |

Every tool is read-only. Keelson never writes to M3 or ION and stores no M3 data.

## Example questions

- "Why is customer order 1000123 stuck? Check M3 and ION."
- "Which ION errors came in overnight, grouped by cause?"
- "What does the MEC mapping for our outbound invoice do?"
- "Which purchase order lines for supplier X are late?"
- "Which M3 API returns item warehouse balances, and what are its fields?"

## Requirements

- Infor M3 CloudSuite (tested on multi-tenant) with the ION API Gateway.
- An Infor administrator to register Keelson once as an authorized app (Web Application) in ION API.
- An AI tool that accepts a remote MCP server with OAuth sign-in. Tested with Claude and ChatGPT; other clients follow the same standard.
- No Infor Velocity Suite needed.

## Connect

1. Register Keelson in Infor OS → API Gateway → Authorized Apps ([setup guide](https://keelsonm3.com/connect.html)).
2. Start the trial at https://keelsonm3.com and upload the `.ionapi` file.
3. Add your workspace address as a custom connector in your AI tool:

```
https://keelson.groundworkit.com.au/w/<your-workspace>/mcp
```

4. Sign in once with your own Infor account.

Step by step: [Claude](https://keelsonm3.com/connect-claude-to-infor-m3.html) · [ChatGPT](https://keelsonm3.com/connect-chatgpt-to-infor-m3.html).

## Security

OAuth 2.1 sign-in as each user, read-only tools, encrypted sign-in tokens, an audit log of which tool was called by whom and when, and access ends the moment you disable the app in ION API. Details: [security overview](https://keelsonm3.com/security.html).

## Links

- [Infor M3 MCP server: what it is and how it compares](https://keelsonm3.com/infor-m3-mcp-server.html)
- [AI connectors for Infor M3 compared](https://keelsonm3.com/compare.html)
- [Triage Infor ION errors with AI](https://keelsonm3.com/ion-errors-with-ai.html)
- Support: info@groundworkit.com.au

Keelson is independent and not affiliated with or endorsed by Infor. Infor and M3 are trademarks of Infor. Claude is a trademark of Anthropic. ChatGPT is a trademark of OpenAI.
