# Herbie the Holler Bot — Changelog

## v1.1 — Cleanup (2026-11-30)
- Character JSON now loads from next to `app.py` (absolute path), not the host's working dir
- Loud `[CHARACTER]` console line on startup: shows what loaded, or why it failed
- A bad JSON load no longer skips MySQL init and slash command sync
- `important_rules` from the JSON now actually reach Herbie (ooc:, ignore rude users, etc.)
- Stickers: JSON is the single source. Removed the hardcoded duplicate list, so stickers are no longer sent twice per message
- Added `.gitignore` (.env, logs, zips, pycache)

## v1.0 — Initial Release (2026-03-26)

### Core Bot
- Discord bot powered by Google Gemini, later switched to ElectronHub for chat
- Character-driven personality loaded from `herbie_character.json`
- Slash commands: `/activate`, `/deactivate`, `/start`, `/private`, `/memory`, `/settings`
- Reaction controls: 💫 to regenerate, 🗑️ to delete
- `!herbie` for help, `!delete #` for message cleanup, `!sync` for slash command sync
- Rate limiting to prevent spam

### AI & Models
- **Chat:** ElectronHub API with `gpt-oss-20b` (primary) and `deepseek-v4-flash` (fallback)
- **Audio:** Google Gemini `gemini-3-flash-preview` for audio analysis
- Character actor system prompt with anti-repetition mandate
- Creative swearing and adult-server tone baked into personality

### Audio Analysis
- Listens to uploaded audio files (mp3, wav, ogg, flac, aac, etc.)
- Discord voice message detection and transcription
- Suno link detection — paste a suno.com link and Herbie listens to the track
- Gives music feedback in-character: genre, instruments, what's hitting, what could hit harder

### Memory
- MySQL persistent memory (hosted on fps.ms)
- Per-user per-channel conversation history
- Survives bot restarts
- `/start` clears local session only — MySQL history preserved
- 30-message memory window

### Reliability
- Per-user async locks to prevent message crossing on fast messages
- Fallback to channel.send if original message is deleted before reply
- Long message splitting for responses over 2000 characters
- Auto-fallback to secondary model if primary fails

### Infrastructure
- Hosted on fps.ms
- MySQL database on db0.fps.ms
- GitHub repo: https://github.com/merciless-artist/herbie-the-holler-bot
