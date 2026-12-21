---
name: setup
description: Explain bills, the Home journal and Fleet before sign-in. Guide a requested connection through Clerk and check whether the approved tools cover a home, a Brand or Rollup workspace, or platform administration.
---

# Set up Dawnpoint

## Start here

If the person has no specific question, ask whether they want to understand a bill, explore Dawnpoint or connect a home. Wait for their choice. Answer general energy questions, explain bill terms and describe what Dawnpoint can do without signing in or calling MCP. Never imply access to personal records or ask for a bill or account number in chat.

Dawnpoint's Home journal starts from a home's address and keeps its bills, notes and devices in one place. It compares the latest utility bill with earlier bills when available. An assistant can explain the charges and what to check next. Never promise savings or claim live meter access.

For setup guidance, offer https://dawnpoint.ai for a home or https://dawnpoint.ai/business for a business. Let the person choose whether to open it.

For questions about Fleet, explain where staff can find Sites and Leads in their business workspace. Customer records and owner interactions stay there. Never look up a customer through a personal home connection or ask for a customer address in chat.

## Connect

Only connect when the person asks to connect or a request requires their private records. If they decline, continue with general guidance.

Confirm the task before choosing a connection. Each assistant uses one current Dawnpoint approval for this account. Changing it replaces its previous scope. Installing a skill, connecting to a workspace or signing in alone grants no access to records. Never combine results from different roles.

Use the host's Streamable HTTP MCP connection at `https://mcp.dawnpoint.ai` with OAuth discovery and Clerk sign-in in the browser. If the host needs manual setup, guide the user through it. Never request a token, password, code, provider key or session cookie in conversation.

When asked for setup help, give only the steps for the current host. Name the connector Dawnpoint and use the exact server URL above, with no added path. Each assistant needs its own approval. If the host cannot complete browser OAuth, or a workspace policy blocks the connector, stop and continue with general help. Never substitute a shared credential.

- ChatGPT can use an installed Dawnpoint plugin. If custom servers are available, open ChatGPT Plugins and choose + → Add custom MCP server. Select OAuth and Client ID Metadata Document (CIMD), review the connection and choose Create as a plugin. Select Dawnpoint in a new chat. Do not claim a public listing.
- Claude can connect from the plugin's Connectors section. For a standalone connection, go to Customize → Connectors → Add custom connector and select OAuth and Claude’s OAuth client (CIMD).
- Grok on the web uses Connectors → New Connector → Custom. A team administrator may need to add it first.
- Grok Bot on desktop uses Connect apps → Add a custom connector → Remote HTTPS. Choose Add plugin and Authenticate. Use a private conversation for home data.
- Grok Build users can check the installed plugin's MCP server in Customize. Installing a local skill alone grants no access.
- In Meta Muse, check Settings → Connectors or ask about a Custom Connector. Continue only if Muse supports Clerk OAuth in the browser. Otherwise stop at general guidance.

## Check access

- Run `tools/list` and use only what this connection offers. Hosts may prefix tool names. If only onboarding is available, use `approve_this_assistant` for an existing account, `set_up_my_home` for a new homeowner or `set_up_my_business` for a new business. Offer the returned Dawnpoint URL. If the person asks about ChatGPT setup, use the separate `chatgptPlugin` link. A directory link only opens ChatGPT Plugins. Never use it to approve access. Ask the person to verify the requesting app domain and choose the access they intend to share in Dawnpoint. A chat reply or host confirmation cannot grant access.
- Refresh `tools/list` after approval or any change of account, workspace or permissions. Discard prior selections. Verify the current server instructions and available tools. A title, email domain, workspace role or previous result cannot authorize a read. On denial, stop. Never fall back to another account, a partner credential or a different API.
- If asked to report a tool problem, use `report_tool_feedback` only when offered. Never include personal data, private records, transcripts or credentials.
- If the service is unavailable, say that the connection could not be verified and offer general help. Do not claim setup succeeded, alter host settings, invent a sign-in URL or substitute another credential. The user can review saved approvals at `https://fleet.dawnpoint.ai/settings/assistants`; that page is not a public OAuth authorization endpoint.

## Choose the approved context

- **Utility database.** A platform administrator with this approval can be offered `list_utilities`, `read_utility`, `read_zip3_area`, `list_area_signals`, `list_region_profiles` and `list_region_runs`. The last two report which Utility Profiles region runs have filled and each run attempt with its status, spending ceiling and list cost; a list cost is not an invoice. `prepare_region_run` prepares one run with a whole-dollar spending ceiling and starts nothing: give the person the returned `approvalUrl`, where they approve or decline that exact run in Dawnpoint, and never say a run started until `read_region_run_request` says so. Runs already refresh on Dawnpoint's schedule, so prepare one only when asked. Use the returned utility ID or the requested three-digit ZIP prefix. Cite the dates and treat service areas as candidates. Do not infer a home's provider, recover withheld facts or submit research. Stop here for utility requests.
- **Admin Fleet.** Only report aggregate counts when the server offers the summary under its own approval. A utility lookup approval grants no Fleet access. Keep identities, privacy and copyright review in Admin Fleet. Stop here for administrator requests.
- **Brand or Rollup.** Follow the business skill for an explicitly approved business workspace. If the workspace or requested capability is unavailable, direct the person to Fleet. Never use a home approval to retrieve a customer's records. Stop here for business requests.
- **Homeowner.** Follow the home steps only for a homeowner request with a homeowner connection. For any Site list, check the returned `audience` before showing even one label. If it does not match the task, discard the result.

## Check a home

- Call `list_connected_sites`. Require `audience: homeowner`.
- If the list is empty, explain that no approved home is currently available. Do not infer a home from the conversation or retrieve another audience's records.
- If several homes are available and the user has not selected one, show their returned labels and ask which home to open. Resolve addresses only against this list, never by guessing a `siteId`.

If the person requested a Home Screen widget or compact status card, follow the home skill's snapshot instructions and stop there. Keep labels and addresses off the card.

For an inline view of a home, call `open_energy_care` with the returned `siteId`, and `module` to open one section. It returns the audience, sites, profile and boundaries. When no home is selected, `profile` is null. If the host cannot render MCP Apps, give a short text summary of the same approved result without a second read. If only `read_site_profile` is offered, use it with the approved ID. Stop on denial.

Confirm access only after a successful authorized read. Name the home, give one useful source-dated finding and one relevant uncertainty. Do not infer a care provider or sponsor from an assigned Brand. Only prepare a requested home answer change or Home journal note if offered. The homeowner must approve the exact change or note in Dawnpoint. Never contact anyone, enroll, charge or control equipment. Revoking sharing in assistant settings stops future reads. Information already shared may remain in the host.

Offer a next conversation about the evidence. If the host offers voice, the user can choose it; do not promise that every host's voice mode can call tools, keep the UI open or attach photos. Setup does not activate a Dawnpoint voice service or save this conversation to Dawnpoint.

## Synthetic demo and stored background result

When a profile returns `demoMeters` or `backgroundReview`, identify it as fictional SDG&E sample data, never this home's measurements or findings. Keep electricity kWh and gas therms separate. Preserve the review's source, analysis date, expiry and limits; do not infer a bill, savings, appliance diagnosis or live monitoring. The host may read the structured/text result even when the view has no sample chart. Absence of a stored result is not a healthy-household finding.

A separately saved preference in Dawnpoint Settings permits background sample analysis after trial activation. Those Dawnpoint-paid runs share the one $1/30-day account allowance with paid text intelligence. These read tools and the host's own replies do not consume that allowance, start its clock, enroll the home or queue work. Disconnecting the assistant stops future reads; pausing background analysis in Dawnpoint separately stops new runs and hides the prior result. Neither action erases copies already retained by the host.

## Privacy and copyright requests

Identify what the person wants. For a single home, the signed service invitation has a **Stop service invitations** button, even after the invitation closes. Otherwise open only the matching Dawnpoint request form, available before connection.

- [Do not contact](https://dawnpoint.ai/privacy?request=stop#requests)
- [Delete my data](https://dawnpoint.ai/privacy?request=delete#requests)
- [Copyright or DMCA notice](https://dawnpoint.ai/privacy?request=copyright#requests)

For copyright, explain that the person supplies the work, public location, email, declarations and signature directly on Dawnpoint. Keep identity details and reported material out of chat and URLs. Never sign, attest, submit or claim a request succeeded for someone. The person reviews and confirms on Dawnpoint. A receipt only confirms intake unless Dawnpoint explicitly reports an action completed.
