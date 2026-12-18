# Connect to AskSia with MCP

**Documentation version:** `1.0.0`

Use a local MCP client that supports `stdio` to run the server bundled with the AskSia browser extension. No pairing, source checkout, or browser developer mode is required. If your client cannot run a local MCP server, use the [Skill CLI](asksia-skill.md) instead. Both provide the same extension features.

Agents MUST follow the [language and communication rules](asksia-agent-capabilities.md#language-and-communication) from the first setup message. Use the user's preferred language, or the language of their request if they have not specified one.

**Use a trusted device.** The extension does not verify the identity of local callers. Other local programs that speak the protocol can also use the signed-in AskSia account. Do not ask the user for credentials.

## Guide updates

If network access is allowed, check the [latest manifest](https://raw.githubusercontent.com/Asksia-ai/Sia-Extension-Agent-Doc/main/manifest.json) once per session before setup or first use of a saved guide. Compare the three numbers in `version` in order with the documentation version above, not the extension version returned by `asksia_ping`.

- On first use or a newer version, get `asksia-mcp.md` and `asksia-agent-capabilities.md` from `https://raw.githubusercontent.com/Asksia-ai/Sia-Extension-Agent-Doc/v<version>/` (`baseUrl`). Use the pair only after both version labels match `version` and the SHA-256 of each file's original bytes matches `sha256[filename]` (before newline conversion).
- Reuse a verified pair if the version and hashes are unchanged. Never downgrade or accept changed hashes for the same version. If the check fails, report it and keep the last verified pair. Ask before replacing local files. This check updates guidance only, never the extension or bridge.

## 1. Locate the installed script

- Verify that the MCP client can run `node --version` and reports Node.js 18 or later.
- Confirm the target browser and profile with the user. Check that AskSia is enabled at `chrome://extensions` in Chrome, `edge://extensions` in Edge, or **Safari → Settings → Extensions** on macOS. If several browsers or profiles run AskSia, ask the user to keep only the intended instance active during setup to avoid connecting to the wrong account.

Replace `<extension-dir>` in the configuration with the **absolute path** to the directory containing `local-bridge/asksia-mcp.mjs`.

**Chrome and Edge:** Use `<user-data-dir>/<profile>/Extensions/<extension-id>/<version>_0` for the enabled version. Typical profile directories are `Default` and `Profile 1`. Choose the ID by installation source:

- Chrome Web Store: `hoipbgndfmmjgamfhipgdepddfhmjleo`. If installed from this store in Edge, use this ID under Edge's user data directory.
- Microsoft Edge Add-ons: `mnkhmhakgaoiegmohlinoboijbbghehh`.

| OS | Chrome user data directory | Edge user data directory |
| --- | --- | --- |
| Windows | `%LOCALAPPDATA%\Google\Chrome\User Data` | `%LOCALAPPDATA%\Microsoft\Edge\User Data` |
| macOS | `~/Library/Application Support/Google/Chrome` | `~/Library/Application Support/Microsoft Edge` |
| Linux | `~/.config/google-chrome` | `~/.config/microsoft-edge` |

**Safari on macOS:** Use `<AskSia app>.app/Contents/PlugIns/SafariExtension.appex/Contents/Resources`. Look for the Mac App Store installation in `/Applications` or `~/Applications`, or run:

```text
mdfind "kMDItemCFBundleIdentifier == 'ai.asksia.ai.extension'"
```

## 2. Configure the MCP server

Add a `stdio` server named `asksia` to the MCP client. Adapt this example to the client's configuration format. Keep the entire script path in one argument, even if it contains spaces. In JSON, use forward slashes or escape each backslash in a Windows path.

```json
{
  "mcpServers": {
    "asksia": {
      "command": "node",
      "args": ["<extension-dir>/local-bridge/asksia-mcp.mjs", "--port", "19483"]
    }
  }
}
```

Let the client start the server. **Do not launch a separate bridge.** The bridge listens only on `127.0.0.1`, on port `19483` by default. The extension automatically searches ports `19483` through `19487` and reconnects without a settings change. Each bridge accepts one extension. Do not run multiple MCP or Skill bridges at once.

## 3. Verify the extension

Call `asksia_ping` with `{}`. If disconnected, leave the server running and retry the ping about every 2 seconds for up to 30 seconds. The extension keeps looking after that. Listing tools only confirms that the server is running.

Read a successful ping or a business command's JSON from `result.content[0].text`. The server does not send a second copy in `structuredContent`. A failed ping can contain a plain-text connection error. A successful `asksia_page_capture` returns a single `image/png` block instead of text.

Only `connected: true` in the **ping response** confirms that the extension answered this request. It does not confirm sign-in. Check `extensionId` and `version` against the enabled installation. Use the store IDs above for Chrome and Edge. Safari generates its own runtime ID. An ID alone cannot distinguish profiles. Report the target browser, script path, port, and current ping response, including the fresh `requestId`.

## 4. Call tools

Agents MUST follow the [notice and tab rules](asksia-agent-capabilities.md#when-to-notify-the-user). Tell the user in chat **before** starting a sync, running a live update check, or taking a screenshot. `noWait: true` does not waive the notice. For a page read, notify the user only if they need to select the page or keep it open. Skip notices for routine lookups, including saved updates, and do not repeat a notice when resuming a wait. Do not assume the user has read the tool description.

Tools use the account signed in to the AskSia extension in the connected browser. For example:

1. Call `asksia_system_info` with `{}` to verify the account. On `LOGIN_REQUIRED`, ask the user to sign in with a non-guest account in the target browser's AskSia extension, then call the same tool again. No server restart is needed.
2. Call `asksia_course_list` with `{"limit":5}` to list the first five known courses.

See the [shared command guide](asksia-agent-capabilities.md) for arguments, results, and how to follow a running operation. Closing the `stdio` session releases the port.

## Troubleshooting

- **Missing script or changed version:** Have the user verify the installation or update. Close the old session, locate `local-bridge/asksia-mcp.mjs` in the current profile or app bundle, update the configured path, and restart the server. Do not substitute a script from a source checkout.
- **Server fails to start:** Check Node.js, the script path, and the port. Rule out another AskSia bridge first. If an unrelated program occupies the port, set `--port` in the configuration to a free port from `19484` through `19487`.
- **Ping disconnected, no reply within 3 seconds, or unexpected ID:** Check the target browser, enabled extension, and other instances. After reconnecting, verify the extension with `asksia_ping` and the account with `asksia_system_info`. Do not automatically repeat the last sync or check.
