---
name: atlas-setup
description: Use when an AI tool cannot reach Graphite Atlas or reaches the wrong thing. Triggers are a connector that shows "Not connected", "Not added", "Needs authentication" or "Authenticate", a 401 or 403, missing Atlas tools, the wrong atlases or a missing atlas, "read-only access", an old setup with npx or @graphite-atlas/mcp-server, or a person who asks how to connect Atlas to their AI.
---

# Atlas setup

Atlas runs one hosted server: `https://graphiteatlas.com/api/mcp` (Streamable HTTP). A person signs
in through the browser with OAuth. The AI tool registers itself: **no key, client ID or client
secret is needed.**

Work through it with the person: one step, then ask what they see. Setup is done when
`list_atlases` returns an atlas they recognise.

First know which AI tool you are running in, and where: website, desktop app or terminal. If you
cannot tell, ask. **Give steps for that tool only.** They are in `references/tools.md`.

**Keys stay out of the chat.** If a person pastes one, do not use or repeat it. Tell them to revoke
it in Atlas: **Settings**, **Developers**, **Revoke**. Say first that anything else using that key
stops working at once.

## 1. Find the fault

Call `list_atlases`. Then match:

| What happens | Cause | Go to |
|---|---|---|
| No Atlas tools at all | Connector not added, not connected, or off in this chat | 2 |
| "Needs authentication", or 401 | Not signed in, or the sign-in ended. It lasts 30 days from the last renewal | 2 |
| 401, and the setup uses a key | Key expired or revoked | 4 |
| The wrong atlases, or one is missing | Wrong Atlas account, no access, or archived | 3 |
| "This API key has read-only access" | The setup uses a read-only key | 4 |
| Reading works, a change gets 403, no key | The person has **Can view** on that atlas | 3 |
| Config has `npx` or `@graphite-atlas/mcp-server` | Old local server. It gets no updates | 5 |

## 2. Connect or sign in again

1. **On a company plan, ask first who may add a connector.** Often only an admin or owner can. That
   person adds Atlas once, then each person signs in with their own Atlas account. Offer to write
   the message to the admin.
2. **Not added:** add a custom connector (also called a custom MCP server) with the address above.
   Choose OAuth if the tool asks. Leave client ID and secret empty.
3. **Added, not signed in:** select the tool's connect, reconnect or authenticate button.
4. The browser shows **Authorize access**. Check the email after "Signed in as". Select
   **Not you?** to change it, then **Approve**.
5. If the tools do not appear, start a new chat and check that the Atlas connector is on in it.

If the tool has no place to add a server by its address, it cannot connect. Say so and stop.

## 3. Wrong atlas, missing atlas, or no edit rights

1. Ask the person to open https://graphiteatlas.com in the browser. Is the atlas there?
2. **Yes, but `list_atlases` does not show it:** the connector uses another Atlas account.
   Disconnect, connect again, and use **Not you?** on the Authorize page. If the setup uses a key,
   the key may be limited to other atlases: go to 4.
3. **No:** call `list_atlases` with `include_archived: true`. If it is still missing, a person who
   manages the atlas must add them with **Share**.
4. **Can read, cannot change:** a person who manages the atlas changes their role to **Can edit**
   under **Share**. You cannot grant access.

## 4. The setup uses a key

First choice: replace the key with the browser sign-in in section 2. A key makes sense for a script,
or to limit the tool to some atlases or to reading.

If they need one: in Atlas, **Settings**, **Developers**, **New App**, then **New Key**. Choose
**Full access** or **Read only**. The key is shown once. They save it as the environment variable
`GRAPHITE_ACCESS_TOKEN`. It goes in the `Authorization` header as `Bearer`, never in the address.

## 5. Replace the old npm server

It does not matter which npm version they ask for: the package is no longer published. Do not
suggest `@latest`.

1. Remove the old server from the tool's settings or config file. Delete only the `graphite-atlas`
   block and keep the others. Restart the tool.
2. Connect to the hosted server (section 2) and check with `list_atlases`.
3. Then revoke the old key, if nothing else uses it.

## When it still fails

Send hello@graphiteatlas.com the exact error, which AI tool and plan they use, and the time it
happened. No key. Once it works, use `using-graphite-atlas` for what to ask first.
