# Install AdAnt in Codex

## Requirements

- ChatGPT desktop with Codex, or Codex CLI with plugin support.
- A browser for AdAnt sign-in and OAuth consent.
- An AdAnt account; paid work uses AdAnt credits separately from host credits.

## ChatGPT desktop / Codex app

1. Open **Plugins**.
2. Add `https://github.com/anyloop/agent-plugin.git` as a personal marketplace
   on the `main` ref.
3. Find AdAnt under **Personal**, install it, and complete the connection or
   authorization prompt.
4. Start a new task so the installed skills and MCP tools are discovered.

Ask “@AdAnt check my credit balance”. A returned balance, even zero,
confirms access. If no balance appears, check **Plugins → Installed → AdAnt**
in the current workspace. Enable it and complete any connection prompt there.

## Connect in ChatGPT

ChatGPT may need its own connection even if Codex already works. Use the
sign-in prompt in ChatGPT, then retry the balance check there. If your GitHub
marketplace plugin is unavailable in this workspace, you can still use Codex
desktop. If your workspace allows custom MCP servers, ChatGPT can also
[connect to the AdAnt server directly](https://developers.openai.com/plugins/deploy/connect-chatgpt).

1. Check for an existing AdAnt connection first. For a custom MCP connection,
   select **Refresh** after sign-in to load the full tool list.
2. If there is no AdAnt connection, choose **Plugins → + → Add custom MCP server**.
   Name it AdAnt, use `https://api.adant.ai/mcp` and choose OAuth.
3. Review the permissions, select **Create as a plugin**, and install it.
   Select it with `@` in a new chat and check the balance. Direct connections
   use the remote tools without the marketplace's packaged skills.

If a previous request might have started, ask AdAnt to list existing tasks
before retrying it. Never paste an access token into a chat.

## Codex CLI

```bash
codex plugin marketplace add anyloop/agent-plugin --ref main
codex plugin add adant@adant-ai
```

The marketplace requests authentication during installation. If the browser
flow was closed or the account needs to change, and the `codex` executable is
available in this terminal, run:

```bash
codex mcp login adant
```

Complete sign-in in Chrome or Safari. If the embedded browser times out, return
to the AdAnt authorization page, copy its full address, and paste it into the
regular browser while the command keeps running. The AdAnt page also provides
a **Copy sign-in link** button for this recovery path.

## Verify

```bash
codex plugin list
codex mcp get adant
```

Start a new Codex task after installation so the AdAnt skills and tools are
discovered. Ask Codex to check your AdAnt credit balance.

## Update

```bash
codex plugin marketplace upgrade adant-ai
codex plugin add adant@adant-ai
```

Start a new task after updating. In ChatGPT desktop, reconnect from the AdAnt
plugin details when prompted. In Codex CLI, re-run `codex mcp login adant` only
if the MCP connection reports that authentication or a newer permission scope
is needed.

## Remove

```bash
codex plugin remove adant@adant-ai
codex plugin marketplace remove adant-ai
```

## First run

Start a new task and send `$adant-init`. It verifies the remote AdAnt connection and account capabilities. State your
research, listening, creator, video or scheduling goal next. No local research
runtime or provider key is required.
