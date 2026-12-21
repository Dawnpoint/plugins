# Dawnpoint

Ask “How do peak hours affect my electricity bill?” or “Where can I find leads in Dawnpoint Fleet?” You can ask general questions before signing in to Dawnpoint. Keep account numbers, passwords and verification codes out of chat. A bill goes to Dawnpoint as described under Add a note or a bill.

## Connect Dawnpoint

Use the instructions for your assistant below. The server address is `https://mcp.dawnpoint.ai` with no added path. Every assistant needs its own Clerk sign-in and approval in Dawnpoint. If an assistant cannot open browser OAuth, stay with general questions. Use a private chat. Never enter a shared key or paste a credential.

Choose the purpose of this connection before approving it.

- **Homeowner** — Choose the homes you want to share. The Dawnpoint view can show evidence for those homes only.
- **Brand or Rollup** — Use [Fleet](https://fleet.dawnpoint.ai/) for Sites and Leads. A business sign-in alone cannot share customer data. Only an explicitly enabled business connection with workspace approval can read selected Site Profiles.
- **Platform administrator** — Choose **Utility database** if offered for public utility and service area lookups. This approval gives no access to private homes. Review privacy and copyright requests in Admin Fleet only.

Each assistant has one current approval per account. Switching the approval replaces the previous scope. Refresh the available tools after any change. If the required option is absent, use Dawnpoint directly.

## Set up Claude

1. In [Your plugins](https://claude.ai/customize/plugins/yours), choose **Add** → **Upload plugin** and select the Dawnpoint plugin ZIP. The plugin includes the skills in this folder.
2. When you want to review your own records, open the plugin and connect **Dawnpoint** under **Connectors**. If your team manages connectors, an owner may need to add it first.
3. Sign in through Clerk in your browser. Ask Claude to connect Dawnpoint. Check the assistant domain on the approval page and select the access you intend to share. You can review or revoke access in [Personal assistants](https://fleet.dawnpoint.ai/settings/assistants).
4. For an approved home, ask “What does Dawnpoint know about my home, and what is still uncertain?” For public utility lookup, try “Which electric utilities cover ZIP prefix 921?”

If you only need the connector, open [Claude Connectors](https://claude.ai/customize/connectors), select **Add custom connector** and enter `https://mcp.dawnpoint.ai`. Choose **OAuth** and **Claude’s OAuth client (CIMD)**. Sign in and approve access as described above.

## Other assistants

- **ChatGPT.** If your account supports [custom MCP servers](https://developers.openai.com/plugins/deploy/connect-chatgpt), open [Plugins](https://chatgpt.com/plugins) and select **+ → Add custom MCP server**. Enter Dawnpoint and the server address above. Choose OAuth and Client ID Metadata Document (CIMD) when prompted. Review the configuration, create the plugin, and select it with `@` in a new chat. The [submission ZIP](https://developers.openai.com/plugins/deploy/submission) is for the developer review process. No public listing is confirmed.
- **Grok.** Open [Connectors](https://grok.com/connectors), select **New Connector → Custom** and enter the server address. Your team may need to [enable the connector](https://docs.grok.com/grok/connectors) first.
- **Grok Bot.** In the [desktop app](https://docs.grok.com/grok-bot/computer-and-apps), use **Connect apps → Add a custom connector → Remote HTTPS**. Enter Dawnpoint and the server address, choose **Add plugin**, then **Authenticate**. Keep home data in a private conversation.
- **Grok Build.** If your workspace permits [local plugins](https://docs.grok.com/build/agents-window/plugins), extract `dawnpoint-grok-build.zip` into `~/.cursor/plugins/local/dawnpoint/`. Confirm `plugin.json` and `mcp.json` are directly inside that folder. Reload Grok Build, then check **Customize** for the skills and MCP server.
- **Meta Muse.** Paste the contents of `dawnpoint-muse.txt` into Muse. Ask about a [Custom Connector](https://www.meta.com/help/superintelligence/1687253048996149/) if you want private records. Support for the browser sign-in still needs verification.
- **Other assistants.** For a compatible remote MCP client, use Streamable HTTP, the same server address and browser OAuth. If your assistant supports Agent Skills, use `dawnpoint-home.zip` or copy the contents of `dawnpoint-home/SKILL.md` into a conversation. A skill supplies instructions. The assistant also needs an MCP connection for a private read.

## Try a compact card

- **Homeowner** — “Show my latest electricity and gas usage on a small card with billing dates. Leave out my address and charges.”
- **Brand or Rollup** — “Show how many of my shared Sites have open Signals.”

These summaries require the corresponding tool on your approved connection. Bill periods can differ by fuel. Signals are findings, and a visit would require separate evidence. If your assistant supports Home Screen widgets, check what it can display on a locked phone before adding one. Widget support and update timing depend on the host.

## Check a homeowner connection

Ask “Show my electric and gas bills.” Hosts with MCP Apps can load the same Dawnpoint view directly from Dawnpoint. Select a bar to inspect the dates, then switch between cost and usage. On a text-only host, ask for a summary by fuel and billing period. Each connection still needs its own approval.

Ask the assistant to show the homes you approved. If prompted, follow its Dawnpoint link and select the homes you want to share. Return to the conversation and refresh the tools. If you still see only setup options, check the app and selected homes in [Personal assistants](https://fleet.dawnpoint.ai/settings/assistants). A successful read confirms access. If a chart cannot open, ask for a text summary instead.

To stop future reads, revoke that assistant in Dawnpoint and disconnect it in the assistant. Previously shared information may remain in your conversation.

## Add a note or a bill

Ask “Add a note to my Home journal that the furnace filter was changed today.” The assistant prepares the note and gives you a Dawnpoint link. Sign in there as yourself, read the note and choose **Add to journal** or **Dismiss**. Nothing is saved until you add it, and a prepared note expires after 15 minutes.

Ask “How do I add my latest bill?” The assistant gives you the link to your home's **Add a bill** sheet and, where it is offered, the address you can email a bill to from your account email.

In ChatGPT you can also attach the bill, as its PDF or a photo of it, and ask to add it to your Home journal. ChatGPT hands Dawnpoint the file, Dawnpoint holds it unopened, and you get a Dawnpoint link. Sign in there as yourself and choose **Add to journal** or **Dismiss**. Nothing is read until you add it, and a held file expires after 15 minutes. If ChatGPT cannot hand the file over, the assistant gives you the Add a bill link instead. In any other app, keep the bill itself out of the chat.

## What stays in Dawnpoint

Changes to your home answers, and notes for your Home journal, require your approval in Dawnpoint. So does a bill you attach in a chat that can pass files along: it is read only after you add it in Dawnpoint yourself. Otherwise a bill is added in Dawnpoint or emailed from your own account address. The plugin cannot control devices or contact anyone. Customer workflows stay in the [Fleet workspace](https://fleet.dawnpoint.ai/). A homeowner approval grants no customer access. Separately administered partner integrations have their own delegated permissions and are outside this package.

[Dawnpoint privacy policy](https://dawnpoint.ai/privacy) · [Terms](https://dawnpoint.ai/terms)

## License

Apache-2.0. See [LICENSE](LICENSE). The license covers this plugin's manifests and skill text; the Dawnpoint service it connects to has its own terms at https://dawnpoint.ai.
