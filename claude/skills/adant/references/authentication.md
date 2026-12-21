# Authentication preflight

On the first AdAnt interaction in this conversation, follow the [team
welcome](welcome.md): `adant_meet_team` when the tools are there, otherwise only
a short connecting line until they are.
This also applies when the user invokes a specialist directly. Then continue
this preflight once; do not recursively restart it. Preserve the requested
specialist scope and use the URL kickoff only for a new, otherwise unspecified
product task. Reconnects do not repeat onboarding.

Run this once at the start of each requested workflow, before product/competitor
research, seed reads, discovery, analysis, generation, or uploads. Read-only
diagnostics may precede it. Reuse a successful
check within that workflow. If authentication later fails, suspend new requests
and use the same recovery below, preserving work already submitted.

## Remote AdAnt connection

Verify the connection in **this chat**. Seeing an @AdAnt mention, plugin
skills, a browser session, or a Codex CLI OAuth status does not prove that
this chat can use the account. Only a successful live probe here does.

1. Discover the remote tools through the host's tool search when available.
   Call `adant_get_credit_balance` as a read-only authentication probe. A zero
   balance still proves authentication; it is not an authentication failure.
   Report the returned available credits unless the team card already shows
   them; `adant_meet_team` is the same probe on a first interaction. Before requested paid work, explain
   that it consumes AdAnt credits and continue without asking for a numeric
   budget or exact-cost approval. Respect any user-supplied limits.
2. If the probe fails or cannot be called, inspect current MCP startup status
   or connection logs when available; errors predating a successful login are
   not evidence of a new failure. An OAuth-required status,
   `reauthenticationRequired`, `invalid_grant`, or an unauthenticated challenge
   starts **connection recovery in this task**. A tool error carrying
   `_meta["mcp/www_authenticate"]` is also a prompt to connect here.
   Missing tools alone do not prove an authentication failure; use the error
   table below for other failures. Do not start research, spend credits, or
   substitute browser discovery while remote authentication is unverified.
3. After a successful probe, check the remote tools required by the selected
   workflow. Durable agent work uses `adant_agent_start`, `adant_list_agent_tasks`
   and the matching creative get/wait/send/respond/stop tools. Check `adant_get_capabilities` for the supported
   roles, agent keys, project types and account availability; no local server
   is required.
   If only the two connection probes are visible after linking, refresh
   the catalog once using the host control below. If workflow tools remain
   missing, report the exact capability gap without another login.

## Connection recovery in the current task

The user's AdAnt task includes initiating the existing connection's sign-in.
Use the host's normal permission controls. Only announce sign-in when
actually started. The user completes browser sign-in and consent.
Never ask for passwords, tokens, or provider API keys.

1. Retain the original product URL, requested scope/counts and completed work.
   Retain the durable `projectId`; for primitive research also retain
   `researchId`, `operationId` values, idempotency keys,
   and the exact arguments of submitted operations before starting recovery.
2. Prefer an exposed host OAuth/reconnect control for the existing AdAnt server.
   - ChatGPT: use its own linking prompt. If tools or the prompt are missing,
     open **Plugins → Installed → AdAnt** in this workspace if available,
     or direct the user there to enable AdAnt and connect if prompted.
     Never use Codex CLI login to authenticate ChatGPT. For an existing
     custom MCP connection, use **Refresh** after linking. If the desktop
     plugin is unavailable here and the workspace allows custom MCP servers,
     offer **Plugins → + → Add custom MCP server**, URL
     `https://api.adant.ai/mcp`, OAuth, then **Create as a plugin**. The user
     reviews permissions and installs it. Do not duplicate an existing
     connection or bypass workspace policy.
   - In a coding agent without a reconnect control, use its own installed CLI.
     - Codex desktop or CLI: check `command -v codex`. Only if the Codex CLI is installed, run `codex mcp login adant`.
     - Claude Code: check `command -v claude`. Run `claude mcp login plugin:adant:adant`
       in a PTY, or use the packaged `adant-claude-setup` login helper.

   These host login commands are allowed during preflight even though research
   itself uses only remote MCP tools. Do not install a CLI, create a duplicate
   MCP server, edit credential stores, or use local bootstrap to replace OAuth.
3. For a CLI login, keep the process alive while the user authorizes. Open or
   present its actual authorization URL; if an embedded browser cannot finish,
   use the same URL in a regular browser while the listener remains running.
   Wait in bounded intervals of at most 45 seconds and update the user at least
   once a minute. A yielded tool call is still running, not a failed login.
   Do not tell the user to retry research while this login is pending.
4. Wait for the host's completion event or the CLI's successful exit. Then use
   an exposed MCP reload/reconnect control once, if needed, and rediscover the
   remote tools. Call `adant_get_credit_balance` again and check the required
   workflow tools. A successful login is not proof that this task's tools have
   refreshed. If the probe still rejects after recovery, report that error
   without automatically starting a second login. Never invent a reload tool
   or use private host interfaces.
5. When verification passes, continue the original request in this task without
   requiring another research prompt. Recover submitted jobs by their existing
   project or operation IDs before starting more work. Retry an uncertain submission only
   with its original idempotency key and identical arguments; do not duplicate
   paid work or allocate a new research ID just because authentication changed.

Attempt one login flow per authentication failure; reuse a pending flow across
turns. If consent is declined, login times out/fails, or no permitted host login
surface is available, stop with the concrete reason and retain resume details.
Do not loop sign-in or change scopes to evade a permission/account denial.

If this host confirmed consent but the probe is still unavailable, say
“AdAnt authorization finished, but I can't verify access in this chat.”
In Codex desktop, reconnect AdAnt in plugin settings when no reload control
is exposed. In ChatGPT, check this workspace's connection as above. If it
cannot run the installed plugin, offer a Codex desktop task with the original
request and retained IDs. For a possible prior submission, ask to recover
the existing task with `adant_list_agent_tasks` before starting anything.

Never send the user through a new-chat loop. Suggest a fresh task at most
once, after an actual installation or connection change that the host cannot
refresh in place. Do not claim the account is connected until the probe
succeeds or promise that no credits were spent on an earlier submission.

## Accurate failure reporting and recovery

Name the failed surface and quote the concise error, without tokens. Separate
what was observed from an unverified cause. State that work has not started
(or where it stopped) and preserve existing artifacts for resumption.

| Evidence | Tell the user and next step |
| --- | --- |
| Remote status says OAuth required, `reauthenticationRequired`, or refresh rejected with `invalid_grant` | Initiate the current-task connection recovery above, wait for consent, recheck the remote connection, and resume the original work. |
| `invalid_grant: session not found` | AdAnt rejected the stored OAuth refresh token because its record could not be found. Do not claim the social account expired or invent why the record disappeared. |
| Tool absent and connection status unavailable | Required remote AdAnt tools are unavailable; the cause is unverified. Ask the user to check AdAnt's MCP connection status in the host. Do not prescribe social login or a reinstall as a proven fix. |
| Timeout, TLS, DNS, or HTTP 5xx | Report the connection/service error. Do not label it an authentication failure or request sign-in without authentication evidence. |
| HTTP 403 / scope or account denial | Report the returned permission/account reason and remedy; do not automatically say the token expired. |
| Collector reports supplier/platform gaps or zero results | Authentication has already succeeded. Report exactly the returned gap or zero results; neither establishes a social login requirement. |

Supplier collection uses AdAnt's server credentials and needs no TikTok or
Instagram account from the user. Reinstalling plugin files does not renew an
OAuth grant. A successful preflight is not a completed research report.
