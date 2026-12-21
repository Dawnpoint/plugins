# Dawnpoint plugins

Dawnpoint is a home energy assistant. The plugin in [`plugins/dawnpoint`](plugins/dawnpoint) connects Claude, ChatGPT, Codex and other assistants to Dawnpoint at `https://mcp.dawnpoint.ai`. Every tool needs sign-in, and you choose which homes to share in Dawnpoint. See the [plugin README](plugins/dawnpoint/README.md) for what it can and cannot do.

## Install

- **Claude Code:** `/plugin marketplace add Dawnpoint/plugins`, then `/plugin install dawnpoint@dawnpoint`.
- **Codex:** `codex plugin marketplace add Dawnpoint/plugins`.
- **Claude and ChatGPT apps:** follow the steps in the [plugin README](plugins/dawnpoint/README.md).

## Support

[dawnpoint.ai](https://dawnpoint.ai) · [Terms](https://dawnpoint.ai/terms) · [Privacy](https://dawnpoint.ai/privacy)

This repository is published from Dawnpoint's private source and updated with each plugin release. Issues are welcome; pull requests are read but not merged here.

## License

[Apache-2.0](LICENSE). The license covers the manifests and skill text in this repository; the Dawnpoint service has its own [Terms](https://dawnpoint.ai/terms).
