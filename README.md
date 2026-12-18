# AskSia browser extension guides

**Documentation version:** `1.0.0`

Use the AskSia extension installed in Chrome, Edge, or Safari (macOS). Choose **one** connection method. Both use the same commands and the AskSia account signed in to the extension.

| Start here | Use it when… | Latest Markdown |
| --- | --- | --- |
| [Skill CLI setup](asksia-skill.md) | You can run Node.js commands in a terminal, script, or local agent. | [Skill](https://raw.githubusercontent.com/Asksia-ai/Sia-Extension-Agent-Doc/main/asksia-skill.md) |
| [MCP setup](asksia-mcp.md) | Your local MCP client can start a `stdio` server. | [MCP](https://raw.githubusercontent.com/Asksia-ai/Sia-Extension-Agent-Doc/main/asksia-mcp.md) |
| [Shared command guide](asksia-agent-capabilities.md) | You need command examples, user notices, or instructions for following a running operation. | [Commands](https://raw.githubusercontent.com/Asksia-ai/Sia-Extension-Agent-Doc/main/asksia-agent-capabilities.md) |

Share the setup guide for your connection method **and** the shared command guide. Run only the bridge bundled with the installed extension, on a trusted device. This repository distributes documentation, not software.

## Get a matching set of guides

The **Latest Markdown** links follow `main`. For a reproducible download:

1. Read the [latest manifest](https://raw.githubusercontent.com/Asksia-ai/Sia-Extension-Agent-Doc/main/manifest.json) once. Its `version` identifies the documentation, not the extension or the MCP protocol.
2. Append each filename to `baseUrl`, which points to the `v<version>` tag in this repository. Keep both guides in the same directory so relative links work.
3. Compare the SHA-256 of each downloaded file with its entry in `sha256` **before** opening or converting the file. Hash the original bytes (UTF-8, LF), not a rendered GitHub page. For example, run `Get-FileHash -Algorithm SHA256 .\asksia-skill.md` in PowerShell or `shasum -a 256 asksia-skill.md` on macOS.

If verification fails, keep the last verified set. The hashes detect incomplete or mixed downloads; they are not a signature independent of this repository.
