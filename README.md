# Jarvis

My personal assistant, built on [Hachi](https://github.com/OpenGigantic/hachi).

- **Brain:** Ollama, running locally (free)
- **Research:** Claude Code on my Claude Pro plan (`skills/claude_research.og`)
- **Voice:** Hachi's web UI with hands-free voice mode
- **Storage:** everything lives on `G:\Jarvis`

## Layout

| Path | What it is |
|---|---|
| `config/settings.toml` | Jarvis settings. **Edit this one.** |
| `skills/` | Jarvis's own `.og` skills |
| `setup.ps1` | One-time setup |
| `start.ps1` | Start Jarvis |
| `scripts/` | Helper scripts used by setup/start |
| `hachi/` | Hachi source (not committed) |
| `data/` | Hachi's config, memory and skills (not committed) |
| `ollama-models/` | Downloaded models (not committed) |
| `workspace/` | Files Jarvis is allowed to work in |

## First-time setup

Needs: Git, Ollama, and Claude Code installed on Windows.

1. Log in to Claude Code once with your Pro account: run `claude` and follow the login.
2. Open PowerShell in `G:\Jarvis` and run:
   ```powershell
   powershell -ExecutionPolicy Bypass -File .\setup.ps1
   ```
3. Quit Ollama from the system tray and reopen it, so it stores models on G:.

Setup links `%LOCALAPPDATA%\hachi` and `%APPDATA%\hachi` to `G:\Jarvis\data`, so
Hachi's memory and config stay on G:. Any existing folder there is moved aside as a
backup first.

## Use

```powershell
.\start.ps1           # chat in the terminal
.\start.ps1 -Web      # web UI with voice: http://127.0.0.1:8787
.\start.ps1 -Doctor   # check the setup
```

Say "ask Claude to research ..." when you want Claude to do the research.

## Notes

- Keep `ANTHROPIC_API_KEY` unset, or Claude Code bills the API instead of Pro.
- Change the Ollama model in `config/settings.toml`, then `ollama pull <model>`.
- Research calls use your Pro plan's usage limits.
