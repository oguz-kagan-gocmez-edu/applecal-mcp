# Privacy: what the plugin runs and sends

- **What it starts.** Claude Code runs `uv run --locked --no-dev --project <plugin folder> applecal-mcp`. On the first start uv installs the exact dependency versions from `uv.lock` (`mcp`, `pydantic`, `pyobjc-framework-EventKit` and what they need) from PyPI into a `.venv` inside the plugin folder, and downloads Python 3.11+ if none is installed. After a plugin update this happens once more.
- **What it reads and writes.** The server only talks to macOS EventKit, the database behind Calendar and Reminders on your Mac. It makes no network requests of its own, has no analytics and writes no events, reminders or logs to disk. For undo, it keeps the last 50 calendar changes, with the events before and after, in memory until the server stops. What a tool returns goes into your Claude conversation; that is the only way your events and reminders leave your Mac through the plugin, and your Claude account's privacy settings apply there. Calendars synced to iCloud, Google or Exchange keep syncing through macOS as usual.
- **Changes to your calendars and reminders.** Only through tools marked as writing or destructive, so Claude can ask before running them:
  - events: `create_event`, `update_event`, `delete_event`, `apply_changes` (several at once), `import_ics` and `undo_change`;
  - reminders: `create_reminder`, `update_reminder`, `complete_reminder` and `delete_reminder`.

  Start the server with `--read-only` to remove all of them, with `--no-reminders` to leave Reminders out, or [hide single calendars](setup.md#choosing-which-calendars-claude-can-touch).
- **The helper app.** `install-app` runs only when you (or Claude, with your go-ahead) run it. It writes the ad-hoc-signed `~/Applications/Apple Calendar MCP.app` around a ~70-line C launcher: compiled with `clang` from a checkout, or prebuilt in the PyPI package. Delete that app to remove it.
- **No accounts or credentials.** The plugin asks for no passwords or tokens. Your calendar accounts stay configured in macOS.
- **Questions.** Open an [issue](https://github.com/oguz-kagan-gocmez-edu/applecal-mcp/issues); please leave private calendar details out of it.

This section covers the plugin and the local server. The [remote connector](remote-connector.md#security-notes) works differently: it runs on your own server or Cloudflare account and signs in to iCloud.
