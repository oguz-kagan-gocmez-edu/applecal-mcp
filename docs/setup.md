# Setup

Pick one way to install. They all use the same macOS permission, so you can switch later.

- [Claude Desktop extension](#claude-desktop-extension-one-click): easiest for Claude Desktop
- [Claude plugin](#claude-plugin): easiest for Claude Code
- [PyPI](#pypi): any MCP client
- [From a clone](#from-a-clone): for development

## Requirements

- macOS 13 or later (macOS 14+ uses the newer full-access permission API)
- Claude Desktop, Claude Code, or another MCP client
- For the Claude Desktop extension, nothing else: Claude Desktop brings uv and Python. For the other setups, Python 3.11+ and [uv](https://docs.astral.sh/uv/)

## Claude Desktop extension (one click)

The easiest way to use it in **Claude Desktop**: no terminal, no config file.

1. Download `applecal-mcp-<version>.mcpb` from the [latest release](https://github.com/oguz-kagan-gocmez-edu/applecal-mcp/releases/latest).
2. Double-click it (or drag it onto Claude Desktop's **Settings → Extensions**) and click **Install**.
3. Ask Claude something like *"what's on my calendar this week?"*. macOS asks once for access to **"Apple Calendar MCP"**: choose **Allow Full Access** for Calendar and, if you use them, Reminders.

The extension's settings page has the same options as the command line: read-only mode, read-only, hidden or only-these calendars, and leaving out Reminders. Claude Desktop installs the server from PyPI with uv. On first start the extension writes the helper app to `~/Applications/Apple Calendar MCP.app` (see [macOS permissions](macos-permissions.md)), and it updates the helper only when a new version changes it.

## Claude plugin

The quickest way to use it in **Claude Code** (and in **Cowork** sessions that run on your Mac) is the plugin. It adds the server and a short skill that teaches Claude the workflow and the one-time permission setup. Install it in Claude Code:

```text
/plugin install applecal-mcp --marketplace oguz-kagan-gocmez-edu/applecal-mcp
```

On Claude Code older than 2.1.275, add the marketplace first:

```text
/plugin marketplace add oguz-kagan-gocmez-edu/applecal-mcp
/plugin install applecal-mcp@applecal-mcp
```

You need [uv](https://docs.astral.sh/uv/) on your `PATH`. The first start takes a little longer while uv installs the dependencies.

Then do the permission setup once. Ask Claude to *"set up calendar access"* and it runs `install-app` and `doctor` for you, or run them yourself as in [PyPI](#pypi). The plugin runs from source, so its `install-app` compiles the helper and needs the Xcode Command Line Tools; without them, `uvx applecal-mcp install-app` installs the same helper prebuilt, and the plugin uses it. If you set up the helper app before, the plugin reuses it. See [macOS permissions](macos-permissions.md) for what the helper app is.

Things to ask:

- *"What does my week look like, and where do I have conflicts?"*
- *"Find two free hours before Friday for the CS350 project and book them."*
- *"Move all my Friday meetings to Monday. Show me the result before you change anything."*
- *"What's due today in Reminders?"*

Plain chats on claude.ai, the desktop app and phones don't run local servers. For those, use the [remote connector](remote-connector.md).

## PyPI

The server is also on PyPI as [`applecal-mcp`](https://pypi.org/project/applecal-mcp/), so `uvx` can run it without a clone. This is the easiest setup: the package carries the helper's launcher prebuilt (for Apple silicon and Intel), so nothing is compiled and Xcode isn't needed:

```bash
uvx applecal-mcp install-app
uvx applecal-mcp doctor
claude mcp add apple-calendar -s user -- uvx applecal-mcp
```

In Claude Desktop, use `"command": "/opt/homebrew/bin/uvx"` and `"args": ["applecal-mcp"]` (run `which uvx` for your path). To install it into an environment of your own instead, run `pip install applecal-mcp`.

Up to 0.4.2 the package was called `apple-calendar-eventkit-mcp`. See [Renamed in 0.5.0](#renamed-in-050).

## From a clone
```bash
git clone https://github.com/oguz-kagan-gocmez-edu/applecal-mcp.git
cd applecal-mcp
uv sync
uv run applecal-mcp install-app   # builds the helper app that holds calendar permission
uv run applecal-mcp doctor        # asks for permission, lists your calendars
```

`doctor` triggers a macOS prompt for **"Apple Calendar MCP"**. Choose **Allow Full Access**. You only do this once: Claude Desktop, Claude Code and Terminal all reuse that permission. From a clone, `install-app` compiles the launcher, so it needs the Xcode Command Line Tools (`xcode-select --install`). The PyPI package doesn't.

### Claude Desktop

Open **Settings → Developer → Edit Config** and add the server (template: [`examples/claude_desktop_config.json`](../examples/claude_desktop_config.json)):

```json
{
  "mcpServers": {
    "apple-calendar": {
      "command": "/opt/homebrew/bin/uv",
      "args": ["--directory", "/Users/YOU/Projects/applecal-mcp", "run", "applecal-mcp"]
    }
  }
}
```

Use absolute paths. Run `which uv` to find yours. Quit Claude Desktop completely (⌘Q) and reopen it.

### Claude Code

```bash
claude mcp add apple-calendar -s user -- uv --directory /Users/YOU/Projects/applecal-mcp run applecal-mcp
```

## Options

```
applecal-mcp [--read-only] [--no-reminders] [--timezone Europe/Istanbul] [--log-level INFO]
applecal-mcp --backend memory --demo     # fake data, no Mac needed
applecal-mcp doctor
applecal-mcp install-app [--dest PATH] [--from-source]
applecal-mcp --backend caldav doctor     # iCloud over CalDAV (CALDAV_* env vars)
applecal-mcp serve-http [--host H] [--port P]   # remote connector
```

`--read-only` and `--no-reminders` can also be set with `APPLE_CALENDAR_READ_ONLY=1` and `APPLE_CALENDAR_NO_REMINDERS=1`, which is how the Claude Desktop extension passes its settings.

## Choosing which calendars Claude can touch

Three options, each a comma-separated list of calendar ids or titles (`doctor` prints both):

| Option | Environment variable | Effect |
|---|---|---|
| `--read-only-calendars` | `APPLE_CALENDAR_READ_ONLY_CALENDARS` | Claude can read these but can't create, change, move or delete anything in them |
| `--hidden-calendars` | `APPLE_CALENDAR_HIDDEN_CALENDARS` | Claude can't see these at all: not in `list_calendars`, no events, ids act as if they don't exist, and their time counts as free |
| `--only-calendars` | `APPLE_CALENDAR_ONLY_CALENDARS` | Shows only these; every other calendar is hidden |

Titles are matched case-insensitively and match every calendar with that title, so use the id when two accounts have a calendar with the same name. If a calendar is in both lists, hidden wins. For example, in Claude Desktop's config:

```json
"args": ["--read-only-calendars", "Work", "--hidden-calendars", "Family,Therapy"]
```

`doctor` shows each calendar as `[rw]`, `[ro]` or `[hidden]` with your settings applied, and warns about names that match nothing (usually a typo). The checks run in front of the backend, so every tool goes through them.

## Renamed in 0.5.0

Up to 0.4.2 the project went by two names: `apple-calendar-mcp` (the repository, the command and the plugin) and `apple-calendar-eventkit-mcp` (the PyPI package). From 0.5.0 on it is `applecal-mcp` everywhere:

- **PyPI.** `apple-calendar-eventkit-mcp` has been removed from PyPI. Replace it with `applecal-mcp` in your config: `uvx applecal-mcp` instead of `uvx apple-calendar-eventkit-mcp`, and `pip install applecal-mcp`.
- **Command.** `apple-calendar-mcp` still works as a second name for `applecal-mcp`.
- **Repository.** The old GitHub address redirects to the new one.
- **Claude Code plugin.** The plugin's name changed with it, so reinstall it once: `/plugin uninstall apple-calendar-mcp`, then install `applecal-mcp` as in [Claude plugin](#claude-plugin).
- **Claude Desktop extension.** Install the new `.mcpb` file and remove the old *Apple Calendar* extension.
- **Unchanged:** the helper app `Apple Calendar MCP.app` (renaming it would make macOS ask for calendar access again) and the Cloudflare Worker's address (renaming it would change your connector URL).

A config that still runs `apple-calendar-eventkit-mcp` no longer starts; switch it to `applecal-mcp`. Configs that use the `apple-calendar-mcp` command can wait.
