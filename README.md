# OmniRoute Quota for Noctalia

A native Noctalia v5 Plugin API 22 bar and panel plugin for monitoring Codex accounts configured in a local OmniRoute installation.

| Plugin | Value |
| --- | --- |
| ID | `teagar/omniroute-quota` |
| Widget | `teagar/omniroute-quota:widget` |
| Panel | `teagar/omniroute-quota:panel` |
| Service | `teagar/omniroute-quota:service` |

## Features

- Live 5-hour and weekly Codex quota windows
- Exact reset countdowns
- Lowest remaining quota in the Noctalia bar
- Per-account plan and active state
- Local 7-day request and token totals from OmniRoute
- No token or credential output

The collector reads OmniRoute's local SQLite database in read-only mode, decrypts access tokens only in memory, and queries OpenAI's official Codex usage endpoint.

## Requirements

- Noctalia Shell 5.0 or newer
- OmniRoute running locally with Codex accounts configured, or a direct OpenCode Codex login
- Node.js 22.5 or newer with `node:sqlite`

## Install

```bash
mkdir -p ~/.local/share/noctalia-custom-plugins
git clone https://github.com/Teagar/noctalia-omniroute-quota \
  ~/.local/share/noctalia-custom-plugins/omniroute-quota
noctalia msg plugins source add teagar-local path \
  ~/.local/share/noctalia-custom-plugins
noctalia msg plugins enable teagar/omniroute-quota
```

Add `teagar/omniroute-quota:widget` to a bar in Noctalia Settings after enabling the plugin.

## Settings

| Setting | Default | Description |
| --- | --- | --- |
| Refresh interval | 120 seconds | Time between live quota checks (30-1800 seconds) |
| Include inactive accounts | Off | Also query disabled OmniRoute Codex connections |
| Show value in bar | On | Display the lowest remaining quota percentage |

## IPC

```bash
noctalia msg panel-toggle teagar/omniroute-quota:panel
noctalia msg plugin teagar/omniroute-quota:service all refresh
```

## Validate

```bash
node --test tests/collector.test.mjs
node scripts/get-omniroute-quota.mjs | jq .
```

## Security

The collector also discovers the direct OpenCode login in `~/.local/share/opencode/auth.json` and deduplicates it against OmniRoute accounts by ChatGPT account ID.

The plugin never writes provider credentials and never returns them to Luau. The helper process retains decrypted credentials only for the duration of each quota request.

## License

MIT
