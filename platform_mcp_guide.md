# Using the Sicuranext Platform with AI assistants (MCP)

The Sicuranext Platform exposes its API as **MCP servers** ([Model Context Protocol](https://modelcontextprotocol.io)).
Connect them to Claude (Claude Code, Claude Desktop, claude.ai) or to OpenAI Codex, and
your assistant can read and manage your workspaces, users, licenses, endpoints, alerts, incidents, logs and
WAAP-protected web applications for you, in plain language.

You don't need a new account. You sign in with the **same credentials you use for the Sicuranext Platform web
console**, and the assistant can see and do **exactly what your account can see and do there**, nothing more.

## The MCP servers

| Server | URL | What it covers |
|---|---|---|
| **Sicuranext Platform Core** | `https://api.platform.sicuranext.com/mcp/core/server` | users, ACL groups and permissions, workspaces, licenses, workspace contacts, API keys, agent installation keys, asset metadata |
| **Sicuranext Platform Monitoring** | `https://api.platform.sicuranext.com/mcp/monitoring/server` | monitored endpoints and agents, security alerts, incidents, automation integrations, log search and export, monitoring licenses and profiles |
| **Sicuranext Platform WAAP** | `https://api.platform.sicuranext.com/v3/waap/mcp` | web applications protected by the WAAP and their plan and tags, WAF mode and rules, protection plugins, IP and ASN bans, IP challenges, DoS protection, cache purge, traffic analytics and real-time logs |

Add only the ones you need. All servers use the streamable HTTP transport and the same sign-in.

## Signing in

You sign in with your Sicuranext Platform account:

1. Add the server URL to your client, as shown in the next sections.
2. The client opens your browser on the usual Sicuranext Platform login page. Single sign-on and multi-factor
   authentication work as they do in the web console.
3. After you log in, the browser hands the session back to your client. The client renews it on its own until
   you disconnect it or your account is blocked.

You don't need to copy or paste any token.

## Claude Code

```sh
claude mcp add --transport http --scope user sicuranext-core       https://api.platform.sicuranext.com/mcp/core/server
claude mcp add --transport http --scope user sicuranext-monitoring https://api.platform.sicuranext.com/mcp/monitoring/server
claude mcp add --transport http --scope user sicuranext-waap       https://api.platform.sicuranext.com/v3/waap/mcp
```

Then, inside Claude Code, run `/mcp`, select each server and choose **Authenticate**: your browser opens on the
Sicuranext Platform login.

- `--scope user` makes the servers available in all your projects.
- Use `--scope project` instead to write them to the project's `.mcp.json` and share them with your team. Each
  person still signs in with their own account.

Check the connection with `claude mcp list`.

## Claude Desktop and claude.ai

### Custom connector (recommended)

1. Open **Settings → Connectors → Add custom connector**.
2. Enter a name (e.g. `Sicuranext Platform Monitoring`) and the server URL, then click **Add**.
3. Click **Connect** and log in with your Sicuranext Platform account.
4. Repeat for the other servers.

Connectors you add on claude.ai are also available in Claude Desktop and in the Claude mobile apps.

On **Team and Enterprise** plans, an organization owner first adds the connector in the organization
settings (**Connectors**). Then each member clicks **Connect** and signs in with their own Sicuranext Platform account.

In a conversation, enable the connectors from the tools menu (the **+** / sliders button) under the message box.

### Local configuration (alternative)

If you can't add custom connectors, Claude Desktop can reach the servers through the `mcp-remote` bridge. This
requires Node.js. Edit `claude_desktop_config.json` (**Settings → Developer → Edit Config**) and restart Claude
Desktop:

```json
{
  "mcpServers": {
    "sicuranext-core": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://api.platform.sicuranext.com/mcp/core/server"]
    },
    "sicuranext-monitoring": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://api.platform.sicuranext.com/mcp/monitoring/server"]
    },
    "sicuranext-waap": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://api.platform.sicuranext.com/v3/waap/mcp"]
    }
  }
}
```

On the first start a browser window opens for the Sicuranext Platform login.

## OpenAI Codex (CLI and IDE extension)

```sh
codex mcp add sicuranext-core       --url https://api.platform.sicuranext.com/mcp/core/server
codex mcp add sicuranext-monitoring --url https://api.platform.sicuranext.com/mcp/monitoring/server
codex mcp add sicuranext-waap       --url https://api.platform.sicuranext.com/v3/waap/mcp
codex mcp login sicuranext-core
codex mcp login sicuranext-monitoring
codex mcp login sicuranext-waap
```

Use a recent Codex version: older versions do not support remote (HTTP) MCP servers with sign-in.

## What you can ask

- *"Which endpoints of workspace ACME are offline, and do they have open alerts?"*
- *"Give me a monitoring posture report of all my workspaces for last month."*
- *"Find the failed logins of user j.doe in the last 24 hours."*
- *"Export the logs of workspace ACME from 1 to 15 November as CSV."*
- *"Who has access to workspace ACME, and with which permissions?"*
- *"Onboard Jane Smith (jane@example.com) in the SOC Operators group."*
- *"Why do I get a forbidden error when I open the incidents page?"*
- *"Show me the traffic and the blocked requests of shop.example.com in the last 24 hours."*
- *"Which IPs are attacking shop.example.com right now? Ban the top one for a day."*
- *"The WAF blocks our checkout form: find the rule that fires and fix the false positive."*
- *"Rate limit the login page of shop.example.com to 10 requests per minute per IP."*

### Guided workflows (skills)

Each server also publishes **skills**: step-by-step procedures for common tasks, which tell the assistant
which tools to call and in which order. Clients that support the MCP skills extension discover them
automatically. With the other clients, the tools work the same and you simply describe the task.

| Server | Skills |
|---|---|
| Core | user onboarding, user offboarding, user account maintenance, user access review, group membership changes, ACL group setup, ACL group deletion, permission troubleshooting, tenant access audit, workspace provisioning, workspace decommissioning, workspace access review, workspace contacts management, workspace license management, workspace agent key rotation, API key management, asset metadata management |
| Monitoring | security alert investigation, incident review, monitoring posture report, log search, log export, log management admins, endpoint health triage, endpoint remediation, endpoint tagging, endpoint service profile, endpoint decommissioning, monitoring license assignment, integrations health check |
| WAAP | WAF rules (write, change, reorder or delete rules, switch the WAF between detection and blocking, fix OWASP CRS false positives) |

## Security

- **Same permissions as the web console.** Every tool call is checked against your account's permissions, exactly
  as in the web console. Connecting an assistant gives it no extra access.
- **The assistant acts as you.** The changes it makes are made with your account. Read-only tools are marked as
  such, so clients can run them freely. Keep your client's confirmation prompts on for the other tools, and read
  what the assistant is about to change before you approve it.
- **Not everything is exposed.** Some sensitive operations, such as creating an API key that covers every
  workspace, are available only from the web console.
- **Protect your session.** Sign in only from clients and computers you trust, and never paste access tokens into
  a chat.
- **Disconnecting.** To stop an assistant's access, disconnect or remove the connector or server from your client.

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `401 Unauthorized` | You are not signed in or the token expired. Sign in again (`/mcp` in Claude Code, **Connect** in Claude, `codex mcp login`). |
| `403` with code `A00004` | Your account lacks the permission the tool needs. Ask the assistant *"which permissions does this need?"* (it can check), then ask your Sicuranext Platform administrator for that permission. |
| `404` on an entity | It does not exist, or it is in a workspace you can't access. |
| The login page does not open | Use a client version that supports MCP sign-in. |

---

## Reference for AI agents

*This section is written for the AI model using these servers.*

- **Servers.** `sicuranext-core` is at `https://api.platform.sicuranext.com/mcp/core/server`;
  `sicuranext-monitoring` is at `https://api.platform.sicuranext.com/mcp/monitoring/server`; `sicuranext-waap` is at
  `https://api.platform.sicuranext.com/v3/waap/mcp`. One sign-in session works on all three.
  - Transport: streamable HTTP.
  - Auth: OAuth 2.1 with PKCE (S256), with discovery through `/.well-known/oauth-protected-resource/...` and
    dynamic client registration. Only interactive user sign-in is supported.
- **Scope.** Every tool call runs with the end user's own permissions. A `403` (`code: A00004`) means the user
  lacks a permission. Do not retry it, and do not look for another tool that gets around it.
  - To explain a `403`, call `post_acl_required_permissions` (Core) with the route, to find what the route needs.
  - Call `get_users_me` (Core) to see what the session holds, and `post_acl_visible_apis` (Core) to list the APIs
    the session can use.
- **Errors.** Errors return the HTTP status and a JSON body `{"detail": "...", "code": "..."}`. Report `detail` to
  the user.
- **Read vs write.** Tools annotated `readOnlyHint: true` have no side effects.
  - Before any other tool, summarise exactly what will change and get the user's explicit confirmation.
  - After a write, check the result with a read tool.
- **Identifiers.** Most tools take workspace, group or user **UUIDs**. Resolve names first: use `search_workspaces`
  for workspaces, the users search tool for users and `search_webapps` (WAAP) for web applications. If more than one
  entity matches a name, ask the user which one they mean.
- **WAAP changes take effect at once.** WAF rules, the WAF mode, bans, challenges, DoS protection and cache purges
  act on live traffic. Before creating or replacing a WAF rule, check it with `validate_waf_rule`. Prefer the
  detection mode, or a narrow rule, to blocking, and remind the user that a ban or a blocking rule can cut off
  legitimate visitors.
- **Pagination.** Search tools return pages. Either page through all of them, or tell the user the list is partial.
- **Skills.** When the client exposes skills (`skills/list`), prefer the skill matching the request. Use only the
  tools listed in the skill's `metadata.pai_available_tools`.
- **Data.** Results may contain personal data and security-sensitive information. Use them only to answer the user,
  and do not repeat tokens or keys.
