# Second Brain Updater

Second Brain Updater is the Obsidian desktop plugin that connects **myObsivault**, the ChatGPT companion, to folders you approve in your local vault.

> [!IMPORTANT]
> OpenAI is currently reviewing **myObsivault v0.3.8**. You can set up Second Brain Updater in Obsidian now. Pairing has to wait until myObsivault appears in the ChatGPT plugin directory. See [issue #1](https://github.com/alex3l3t33/second-brain-updater-obsidian/issues/1) for the name change and review status.

It can search and read approved notes, analyze relationships among them, preview proposed changes, and apply authorized updates with backups and conflict checks. Note deletion is intentionally unsupported.

## Requirements

- Obsidian desktop 1.6.0 or later.
- For pairing after publication, install **myObsivault** in ChatGPT and connect a free MyPlusApps account through Auth0.
- Obsidian must be running and connected when ChatGPT accesses the local vault.

This plugin is desktop-only because it runs a loopback-only local bridge and uses desktop networking APIs.

## Setup

### In Obsidian now

1. Install and enable Second Brain Updater in Obsidian.
2. Open **Settings → Second Brain Updater**.
3. Add one vault-relative folder per line under **Allowed folder roots**. Access is denied when no roots are approved.
4. Keep **Automation policy** set to **Preview only** unless you explicitly want conflict-free scheduled updates inside approved roots.

### In ChatGPT after publication

1. Search the [ChatGPT plugin directory](https://chatgpt.com/plugins) for **myObsivault**, install it, and connect your account.
2. Select `@myObsivault` in a chat and ask for a pairing code.
3. Enter the code in **Settings → Second Brain Updater → Pairing code** in Obsidian and select **Pair**.

See the [setup guide](SETUP.md) for a folder example, connection checks, and help with older pairing instructions.

## Privacy and network disclosure

Second Brain Updater accesses only folders explicitly approved in its settings. It does not expose the local bridge to the public internet and does not support deleting notes.

When public relay is enabled, the plugin makes an outbound encrypted connection to `https://obsidian.myplusapps.fr`. Authentication is provided by Auth0 and hosting by Cloudflare. The relay carries authorized tool requests and the minimum note data needed to complete them. See the [privacy policy](https://obsidian.myplusapps.fr/privacy), [terms](https://obsidian.myplusapps.fr/terms), and [security documentation](./SECURITY.md).

The plugin contains no advertising, client-side telemetry, analytics, or payment flow. It does not require an OpenAI API key.

## Safety model

- Every read and write is checked against the approved folder roots.
- Writes are previewed and staged before application.
- Source hashes prevent overwriting newer edits.
- Existing files are backed up before mutation.
- Internal change-set and backup folders cannot be exposed as approved note roots.
- Deletion is not available.

## Support

If Second Brain Updater has earned a place in your workflow, thank you — your appreciation means a lot and helps support its continued development. You can [support the project on Ko-fi](https://ko-fi.com/alexandre42682).

## Development

```bash
npm install
npm run build
npm test
```

The release assets expected by Obsidian are `main.js`, `manifest.json`, and `styles.css`.

## License

MIT
