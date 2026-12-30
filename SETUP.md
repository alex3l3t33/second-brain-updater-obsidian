# Set up Second Brain Updater with myObsivault

**OpenAI is currently reviewing myObsivault v0.3.8.** The ChatGPT plugin is unavailable in the directory while review is pending. You can prepare your vault now and return here for pairing after publication.

Some versions of the desktop plugin still show `@obsidian` in the pairing instructions. The ChatGPT companion is now called **myObsivault**. The desktop plugin is still called **Second Brain Updater**. You can keep your installation and folder permissions while you wait. See [issue #1](https://github.com/alex3l3t33/second-brain-updater-obsidian/issues/1) for background.

## Prepare your vault now

1. Install and enable **Second Brain Updater** in Obsidian desktop 1.6.0 or later.
2. Open **Settings → Second Brain Updater**.
3. Under **Allowed folder roots**, enter one folder path per line, relative to the vault. For example, enter `Projects/Research` to share just that folder and its subfolders. Leave the field empty to deny access.
4. Choose **Preview only** under **Automation policy** to prevent scheduled writes.

You can stop here until myObsivault is published.

## Pair after publication

1. Keep Obsidian open with the vault you want to connect.
2. Find **myObsivault** in the [ChatGPT plugin directory](https://chatgpt.com/plugins), install it, and sign in to your MyPlusApps account through Auth0.
3. In a new chat, select `@myObsivault` and ask “Create a pairing code for my desktop plugin.”
4. In Obsidian, open **Settings → Second Brain Updater** and scroll to **Public ChatGPT marketplace connection**.
5. Paste the code into **Pairing code** and select **Pair**. If the code expires, request a new one. Keep your **Bridge token** private. You never need to paste it into ChatGPT.

## Check the connection

Under **Connection status**, look for **Public relay: connected**. If it says disconnected, check that **Enable public relay** is on and the correct vault is open.

In ChatGPT, ask `@myObsivault` “Which vault is connected and which folders are approved?” Check the answer against **Allowed folder roots** before requesting any changes.
