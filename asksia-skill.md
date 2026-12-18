# Connect to AskSia with the Skill CLI

**Documentation version:** `1.0.0`

Use the CLI bundled with the AskSia browser extension from a terminal, a local script, or an agent that can run local commands. Start the bridge once, then use the same script to send commands. You do not need an agent, [MCP](asksia-mcp.md), pairing, a source checkout, or browser developer mode.

Agents MUST follow the [language and communication rules](asksia-agent-capabilities.md#language-and-communication) from the first setup message. Use the user's preferred language, or the language of their request if they have not specified one.

**Use a trusted device.** The extension does not verify the identity of local callers. Other local programs that speak the protocol can also use the signed-in AskSia account. The CLI handles its bridge session key automatically. Do not ask the user for credentials or send commands from a web page.

## Guide updates

If network access is allowed, check the [latest manifest](https://raw.githubusercontent.com/Asksia-ai/Sia-Extension-Agent-Doc/main/manifest.json) once per session before setup or first use of a saved guide. Compare the three numbers in `version` in order with the documentation version above, not the extension version returned by `ping`.

- On first use or a newer version, get `asksia-skill.md` and `asksia-agent-capabilities.md` from `https://raw.githubusercontent.com/Asksia-ai/Sia-Extension-Agent-Doc/v<version>/` (`baseUrl`). Use the pair only after both version labels match `version` and the SHA-256 of each file's original bytes matches `sha256[filename]` (before newline conversion).
- Reuse a verified pair if the version and hashes are unchanged. Never downgrade or accept changed hashes for the same version. If the check fails, report it and keep the last verified pair. Ask before replacing local files. This check updates guidance only, never the extension or bridge.

## 1. Locate the installed script

- Run `node --version` to verify that Node.js 18 or later is available. The environment must support a long-running background process.
- Confirm the target browser and profile with the user. Check that AskSia is enabled at `chrome://extensions` in Chrome, `edge://extensions` in Edge, or **Safari → Settings → Extensions** on macOS. If several browsers or profiles run AskSia, ask the user to keep only the intended instance active during setup to avoid connecting to the wrong account.

Replace `<extension-dir>` in every command with the **absolute path** to the directory containing `local-bridge/asksia-skill.mjs`.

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

## 2. Start one local bridge

Run the script **without a subcommand**. Leave this process running and run subsequent commands in a separate process under the same OS user account.

```text
node "<extension-dir>/local-bridge/asksia-skill.mjs" --port 19483
```

The bridge listens only on `127.0.0.1`, on port `19483` by default. The extension automatically searches ports `19483` through `19487` and reconnects without a settings change. Each bridge accepts one extension. Do not run multiple Skill or MCP bridges at once. If you change ports, use the same `--port` on **every command**.

## 3. Verify the extension

```text
node "<extension-dir>/local-bridge/asksia-skill.mjs" status --port 19483
node "<extension-dir>/local-bridge/asksia-skill.mjs" ping --port 19483
```

- `status` (`GET /status`) reports only the bridge's `connected` flag and `port`. If disconnected, leave the bridge running and check again about every 2 seconds for up to 30 seconds. The extension keeps looking after that.
- `ping` (`GET /asksia_ping` or `POST /asksia_ping`) tests a live round trip. Only `connected: true` in the **ping response** confirms that the extension answered this request. It does not confirm sign-in.

Check `extensionId` and `version` against the enabled installation. Use the store IDs above for Chrome and Edge. Safari generates its own runtime ID. An ID alone cannot distinguish profiles. Report the target browser, script path, port, and current ping response, including the fresh `requestId`.

## 4. Run commands

Agents MUST follow the [notice and tab rules](asksia-agent-capabilities.md#when-to-notify-the-user). Tell the user in chat **before** starting a sync, running a live update check, or taking a screenshot. `--no-wait` does not waive the notice. For a page read, notify the user only if they need to select the page or keep it open. Skip notices for routine lookups, including saved updates, and do not repeat a notice when resuming a wait. The CLI does not notify the user on your behalf.

Commands use the account signed in to the AskSia extension in the connected browser. First verify the account, then list the first five known courses:

```text
node "<extension-dir>/local-bridge/asksia-skill.mjs" system info --port 19483
node "<extension-dir>/local-bridge/asksia-skill.mjs" course list --limit 5 --port 19483
```

Each command that requires sign-in writes one JSON object to standard output. For `success: true`, read `data`; a sync or check may still be running. For `success: false`, the CLI exits with a nonzero status. Inspect `error.code`. If it is `LOGIN_REQUIRED`, ask the user to sign in with a non-guest account in the target browser's AskSia extension, then rerun `system info`. No bridge restart is needed.

See the [shared command guide](asksia-agent-capabilities.md) for options, results, and how to follow a running operation. When finished, stop the bridge you started to release the port.

## Troubleshooting

- **Missing script or changed version:** Have the user verify the installation or update. Stop the old bridge and locate `local-bridge/asksia-skill.mjs` in the current profile or app bundle. Do not substitute a script from a source checkout.
- **Bridge fails to start or cannot be reached:** Check Node.js, the OS user, the background process, and the port. Rule out another AskSia bridge first. If an unrelated program occupies the port, choose a free port from `19484` through `19487`.
- **Ping disconnected (503), no reply within 3 seconds (504), or unexpected ID:** Check the target browser, enabled extension, and other instances. After reconnecting, verify the extension with `ping` and the account with `system info`. Do not automatically repeat the last sync or check.
