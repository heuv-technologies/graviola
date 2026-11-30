# Connect Graviola to OpenAI Codex CLI

Use this guide to connect the Graviola remote MCP server to Codex CLI. Codex also shares this MCP configuration with its IDE extension and the ChatGPT desktop app on the same host.

## Requirements

- Codex CLI installed and available as `codex` in your terminal.
- A Graviola account and a workspace you are authorized to use.
- Network access to `https://mcp.graviola.dev/api/mcp`.

Graviola uses Streamable HTTP. Protected workspace operations require OAuth sign-in or an authorized workspace API key. This walkthrough uses OAuth so you do not put a secret in shell history or a project file.

## Add the remote MCP server

In a terminal, run:

```sh
codex mcp add graviola --url https://mcp.graviola.dev/api/mcp
```

Start OAuth sign-in:

```sh
codex mcp login graviola
```

Complete the Graviola authorization in the browser and return to the terminal. If the terminal cannot launch a browser, use:

```sh
codex mcp login graviola --no-browser
```

Open the authorization URL it prints, sign in, then paste the full redirect URL back into the terminal when prompted.

Confirm that Codex has the server configured:

```sh
codex mcp list
```

In the Codex terminal UI, run `/mcp` to inspect the active server and its tools. The ChatGPT desktop app and Codex IDE extension share the host configuration, so restart the client if Graviola does not appear immediately.

## Verify access safely

Start with a read-only request:

> Show my Graviola workspace, available credits and projects. Do not run a people search, reveal contact details, or send email.

Check that the workspace is the one you intended to connect. Available fields, permissions and credits depend on the signed-in workspace and its current plan. Review any requested action before approving it.

## Troubleshooting

| Symptom | What to check |
| :--- | :--- |
| `graviola` is missing from `codex mcp list` | Re-run the `codex mcp add` command and check the terminal output. |
| Server appears but asks to authenticate | Run `codex mcp login graviola` and complete OAuth. |
| Browser cannot return to the terminal | Use `--no-browser` and paste the full redirect URL as prompted. |
| Sign-in succeeds but workspace access is denied | Confirm workspace membership and the access level granted to Graviola. |
| Search or contact fields are unavailable | Check the current workspace permissions, plan, available fields and remaining credits. |

For connection-specific errors, share the Codex version, HTTP status and a redacted error message with [Graviola support](mailto:toni@graviola.dev). Never share API keys, OAuth codes, cookies, candidate records or mailbox contents.

## References

- [OpenAI Codex MCP setup](https://developers.openai.com/codex/mcp/)
- [Graviola connection guide](connect.md)
- [Graviola MCP authentication diagnostics](mcp-authentication-diagnostics.md)
- [Graviola product guide](https://graviola.dev/product)
