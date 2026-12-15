# Using the Sicuranext Platform with AI assistants (MCP)

The Sicuranext Platform exposes its API as **MCP servers** ([Model Context Protocol](https://modelcontextprotocol.io)).
Connect them to Claude (Claude Code, Claude Desktop, claude.ai) or to OpenAI Codex, and
your assistant can read and manage your workspaces, users, licenses, endpoints, alerts, incidents, logs and
WAAP-protected web applications for you, in plain language.

You don't need a new account. You sign in with the **same credentials you use for the Sicuranext Platform web
console**, and the assistant can see and do **exactly what your account can see and do there**, nothing more.

Agents configuring a connection can start with the
[setup and verification checklist](#set-up-and-verify-the-active-session).

## The MCP servers

| Server | URL | What it covers |
|---|---|---|
| **Sicuranext Platform Core** | `https://api.platform.sicuranext.com/mcp/core/server` | users, ACL groups and permissions, workspaces, licenses, workspace contacts, API keys, agent installation keys, asset metadata |
| **Sicuranext Platform Monitoring** | `https://api.platform.sicuranext.com/mcp/monitoring/server` | monitored endpoints and agents, security alerts, incidents, automation integrations, log search and export, monitoring licenses and profiles |
| **Sicuranext Platform WAAP** | `https://api.platform.sicuranext.com/v3/waap/mcp` | web applications protected by the WAAP and their plan and tags, WAF mode and rules, protection plugins, IP and ASN bans, IP challenges, DoS protection, cache purge, traffic analytics and real-time logs |

Add only the ones you need. All servers use Streamable HTTP and the same Sicuranext account. Authorize each
server in the client you plan to use. Your browser may reuse your Sicuranext sign-in session.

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

## ChatGPT desktop app

1. Open **Settings → MCP servers**. Add each missing server as **Streamable HTTP** using its URL from
   [the MCP server list](#the-mcp-servers). Save and follow the app's restart prompt if it appears.
2. Select **Authenticate** for each server that requires sign-in and complete the Sicuranext login in your browser.
3. In the conversation where you plan to use the servers, type `/mcp` to check the connections. Then ask a read-only
   question such as *"How many web applications are in workspace ACME?"* to verify Core and WAAP, or
   *"Summarize monitored assets for workspace ACME"* to verify Monitoring.

If the servers work in the CLI and the desktop conversation reports `Auth required`, see
[Authentication in ChatGPT desktop on macOS](#authentication-in-chatgpt-desktop-on-macos).
[OpenAI's MCP setup guide](https://learn.chatgpt.com/docs/extend/mcp#configure-in-the-chatgpt-desktop-app)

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
- *"Is shop.example.com ready to switch the WAF from detection to blocking? Show me what would have been blocked."*
- *"Put api.example.com behind the WAAP: origin 203.0.113.10 on port 443, plan pro, it's an API with no web pages."*

### Guided workflows (skills)

Each server also publishes **skills**: step-by-step procedures for common tasks, which tell the assistant
which tools to call and in which order. Clients that support the MCP skills extension discover them
automatically. With the other clients, the tools work the same and you simply describe the task.

| Server | Skills |
|---|---|
| Core | user onboarding, user offboarding, user account maintenance, user access review, group membership changes, ACL group setup, ACL group deletion, permission troubleshooting, tenant access audit, workspace provisioning, workspace decommissioning, workspace access review, workspace contacts management, workspace license management, workspace agent key rotation, API key management, asset metadata management |
| Monitoring | security alert investigation, incident review, monitoring posture report, log search, log export, log management admins, endpoint health triage, endpoint remediation, endpoint tagging, endpoint service profile, endpoint decommissioning, monitoring license assignment, integrations health check |
| WAAP | WAF rules (write, change, reorder or delete rules, switch the WAF between detection and blocking, fix OWASP CRS false positives) |

The WAF of every web application is [Karna](https://karna.sicuranext.com/), the open-source, OWASP CoreRuleSet
compatible WAF engine made by Sicuranext. The WAF rules skill teaches the assistant the Karna rule format and the
part of it the WAAP accepts; the full rule language is documented at
[karna.sicuranext.com/docs/rules.html](https://karna.sicuranext.com/docs/rules.html).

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
| `401 Unauthorized` or `Auth required` | The client has no usable OAuth credentials for this server. Sign in again from the client you plan to use, then verify access in the same conversation. |
| The CLI works, but ChatGPT desktop reports `Auth required` | The clients may be using different credential stores. See [Authentication in ChatGPT desktop on macOS](#authentication-in-chatgpt-desktop-on-macos). |
| `Timed out waiting for OAuth callback` | Start a new sign-in and continue in the new browser tab. If prompted to request a new one-time code, use the latest code. |
| `403` with code `A00004` | Your account lacks the permission the tool needs. Ask the assistant *"which permissions does this need?"* (it can check), then ask your Sicuranext Platform administrator for that permission. |
| `404` on an entity | It does not exist, or it is in a workspace you can't access. |
| The login page does not open | Use a client version that supports MCP sign-in. |

WAAP error codes (in the `code` field of the error):

| Code | Meaning |
|---|---|
| `W00003` | The hostname or an alias is already used by another web application. |
| `W00004` | The plan is not among the WAAP licenses of the workspace. |
| `W00005` | The web application would be inconsistent (e.g. a port that doesn't match the protocol, an alias equal to the hostname). |
| `W00008` | IP challenges and DoS protection need the JS challenge protection of the web application to be on. |
| `W00009` | The plan of the web application doesn't include this protection or this change. |
| `W00011` | The web application has no WAF. |
| `W00013` | The web application already has the number of WAF rules its plan allows. |
| `W00014` | The WAF changed since it was read (someone else edited it): read it again and retry. |
| `W00015` | The WAF rule is managed by Sicuranext: it can be read, not changed. Ask Sicuranext support. |
| `B00003` | The workspace has no license for the plan. |

### Authentication in ChatGPT desktop on macOS

If the CLI can use a server and the desktop conversation fails during initialization with `Auth required`,
start by authenticating that server from **Settings → MCP servers** in the desktop app. The desktop app can use a
different OAuth credential store from the standalone CLI. [Related Codex issue](https://github.com/openai/codex/issues/63552)

If the error persists, the following workaround was verified with ChatGPT desktop **26.1212.21740** on macOS.
Use the Codex CLI bundled with the desktop app and reauthorize the server using the app's credential store.

```sh
"/Applications/ChatGPT.app/Contents/Resources/codex-cli/CodexCLI.app/Contents/MacOS/codex" \
  -c features.secret_auth_storage=true mcp login sicuranext-core
```

Replace `sicuranext-core` with the configured name of each affected server and run the command once per server.
For a project-scoped server, run it from that project's directory. Then check `/mcp` in the desktop conversation
and repeat the read-only request.

---

## Reference for AI agents

### Set up and verify the active session

1. Inspect the active client's MCP tool list before adding servers. Reuse existing registrations and keep their
   names and scope. If a server is missing, use the setup steps for the client and host running this conversation.
2. If initialization returns `Auth required`, start OAuth in that client. The user completes sign-in and enters any
   one-time code in the browser. If a desktop conversation fails while the standalone CLI works, follow
   [the desktop authentication steps](#authentication-in-chatgpt-desktop-on-macos).
3. After sign-in, check the active tool list again and run one read-only call per server. Use `get_users_me` for
   Core, `assets_summary` for Monitoring, and `search_webapps` with `rows: 1` for WAAP. When checking a specific
   workspace with Monitoring or WAAP, pass its UUID in `workspace_ids`.
4. Report each server as verified, awaiting sign-in, or unavailable in the active conversation. Label any test
   run from a separate CLI process as CLI verification.

### Server and tool conventions

- **Servers.** `sicuranext-core` is at `https://api.platform.sicuranext.com/mcp/core/server`;
  `sicuranext-monitoring` is at `https://api.platform.sicuranext.com/mcp/monitoring/server`; `sicuranext-waap` is at
  `https://api.platform.sicuranext.com/v3/waap/mcp`. Each server needs OAuth authorization in the current client.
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
- **WAAP: see the [WAAP section](#waap-web-applications-and-their-waf) below** for onboarding, WAF rules, false
  positives and attacks.
- **Pagination.** Search tools return pages. Either page through all of them, or tell the user the list is partial.
- **Skills.** When the client exposes skills (`skills/list`), prefer the skill matching the request. Use only the
  tools listed in the skill's `metadata.pai_available_tools`.
- **Data.** Results may contain personal data and security-sensitive information. Use them only to answer the user,
  and do not repeat tokens or keys.

### WAAP: web applications and their WAF

- **Onboarding a web application.** `create_webapp` takes `hostname`, `aliases`, `ip` (the origin, an **IPv4**
  address), `port`, `protocol` (`http` or `https`, matching the port) and `plan` (`basic`, `pro`, `business`,
  `enterprise`, among the workspace licenses). The WAF is attached at once **in detection** (it logs, it does not
  block).
  - For an API with no web pages, turn off the protections meant for browsers (`switch_cache_plugin`,
    `switch_wordpress_plugin`, `switch_js_challenge_plugin` with `enable: false`): a JS challenge breaks API clients.
  - The web application is protected only once its DNS points to the WAAP. Tell the user to change the DNS record as
    shown in the web console, and to keep the old record until the new one answers.
  - Recommend that the origin accept traffic **only from the WAAP addresses** (firewall or web server allowlist): an
    origin that answers anyone can be attacked directly and the WAF never sees it. The current list of addresses is
    available from Sicuranext support.
- **WAF rules.** Use the WAF rules skill when the client exposes it. Otherwise:
  1. `get_waf` (mode, rules count and limit, `version`), then `list_waf_rules`: rules run in order, the ones managed
     by Sicuranext (`managed: true`, ids without the `waap-` prefix) first and read-only.
  2. Prefer a recipe (`list_waf_recipes`): block an IP, a path or a User-Agent, restrict methods, rate limit, exclude
     CRS rules or one argument/cookie/header under a path, skip body inspection, sanitize a parameter, alert. Write a
     free Karna `rule` only when no recipe fits.
  3. `validate_waf_rule` before every `create_waf_rule` / `replace_waf_rule`; on a `422`, fix the rule from the
     `loc` and `msg` of each error. Show the user the rule it returns and wait for confirmation. Send the `version`
     you read; on `W00014` read again and retry.
  4. Read the result back with `get_waf_rule`.
- **Writing a free Karna rule.** The WAAP accepts part of the Karna format:
  - no `id` (the WAAP assigns `waap-` + 8 hex); `phase` is `access` or `header_filter` (`response.*` variables need
    `header_filter`); exactly one of: `fixed_response` with a 4xx status, `fix_matched_parts`, `rate_limit`,
    `log_only`, or a `rule_control` exclusion with no action;
  - regular expressions are **RE2** (no lookarounds, no backreferences); match the client IP on
    `request.forwarded_addr` with `ipMatch`;
  - write `"negated": true`, not `!op`; `pmFromFile`, `unconditionalMatch` and state shared between requests are not
    available (for repeated offenders use a `rate_limit` or the ban tools);
  - an exclusion must be keyed on the path, the method or the client address, never on a header or an argument
    alone.
- **Karna pitfalls.**
  - `transform` applies to the **variable**, not to `value`: with `lowercase` on `request.path`, write `value` in
    lowercase.
  - In a phase the first rule that blocks, sanitizes or rate limits stops the evaluation. A `rate_limit` on a path
    also stops it for the requests under the limit, so a blocking rule on the same path must come **before** it
    (`position` on create, or `reorder_waf_rules`).
  - An exclusion affects only the rules evaluated after it, the CRS included: put it before the user rules it must
    affect.
  - In detection no rule blocks, rate limits or sanitizes: a new rule on a web application in detection only logs.
- **False positives.** Find the blocked request with `analytics_realtime_logs` (filters by web application, URI,
  client IP, status), open it with `get_realtime_log` to read the rules triggered and the matched argument, cookie or
  header, and use `analytics_realtime_top` (`dimension: rule_id`) to see how often each rule fires. Fix it as
  narrowly as possible: `exclude_target` (one argument out of some rules, under a path) before `exclude_rule` (rules
  off under a path) before `skip_body_inspection`. Never switch off a CRS family on the whole site to silence one
  request. If the block comes from a request that is too large or has too many arguments, don't look for a rule:
  tell the user to contact Sicuranext support.
- **From detection to blocking.** Recommend `set_waf_mode` with `blocking: true` only after the real-time logs of
  real traffic (at least several days, working days included) show no false positives left. After the switch, check
  the logs again by path and by method, not only the totals.
- **An attack in progress.** `analytics_realtime_top` (`dimension`: `client_ip`, `asn`, `country`, `path`, `rule_id`, `method`) to see who and what; then the
  narrowest answer: `ban_ip` / `ban_asn` or `challenge_ip` with a duration (`ttl` is in **milliseconds**, at most 30 days), a `rate_limit` recipe on the path
  under attack, `enable_dosp` for a flood. Banning an ASN can cut off legitimate users of the same provider: say so.
  Check the effect with the real-time logs a few minutes later.

