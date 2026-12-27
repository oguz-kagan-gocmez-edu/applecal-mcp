# applecal-mcp

[![CI](https://github.com/oguz-kagan-gocmez-edu/applecal-mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/oguz-kagan-gocmez-edu/applecal-mcp/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/python-3.11%2B-blue)
![Platform](https://img.shields.io/badge/platform-macOS-lightgrey)
![License](https://img.shields.io/badge/license-MIT-green)

A [Model Context Protocol](https://modelcontextprotocol.io) server that lets Claude **read and manage your Apple Calendar and Reminders**: list your schedule, find free time, and create, move or delete events, including recurring ones. Larger changes can be previewed first and undone afterwards.

It talks to macOS through Apple's **EventKit** framework. That is the same database Calendar.app uses, so every account synced on your Mac (iCloud, Google, Exchange, your university's Outlook) shows up through one interface. Nothing leaves your machine except what Claude reads in the conversation.

<!-- mcp-name: io.github.oguz-kagan-gocmez-edu/applecal-mcp -->

```text
You:    Find me two free hours this week for the CS350 project, then block them.
Claude: ▸ get_time_context  ▸ find_free_slots  ▸ create_event
        Booked "CS350 project" Thu 13:00–15:00 in Work. Wednesday 09:00–11:00 was also free.

You:    What does my day look like?
Claude: ▸ agenda
        Lecture until 12:00, then lunch, which overlaps it by 30 minutes. You're free
        12:30–16:00. The 16:00 design review is still waiting for your reply.
```

## Install

| Where you use Claude | What to do |
|---|---|
| **Claude Desktop** (Mac) | Download the `.mcpb` file from the [latest release](https://github.com/oguz-kagan-gocmez-edu/applecal-mcp/releases/latest), double-click it and click **Install** |
| **Claude Code** | `/plugin install applecal-mcp --marketplace oguz-kagan-gocmez-edu/applecal-mcp` |
| **Another MCP client** | Run it from PyPI, as below |
| **claude.ai, iPhone, iPad, Android** | Host your own [remote connector](https://github.com/oguz-kagan-gocmez-edu/applecal-mcp/blob/main/docs/remote-connector.md), free on Cloudflare Workers (iCloud calendars only) |

From PyPI, with [uv](https://docs.astral.sh/uv/) installed:

```bash
uvx applecal-mcp install-app   # adds the helper app that holds the calendar permission
uvx applecal-mcp doctor        # asks for access and lists your calendars
```

Then set your client to run `uvx applecal-mcp`. When macOS asks, choose **Allow Full Access**.

You need macOS 13 or later. Details for each method are in the [setup guide](https://github.com/oguz-kagan-gocmez-edu/applecal-mcp/blob/main/docs/setup.md). If the server can't see your calendars, read [macOS permissions](https://github.com/oguz-kagan-gocmez-edu/applecal-mcp/blob/main/docs/macos-permissions.md).

## What it can do

- **See your schedule:** daily agenda, search, conflicts, duplicates, and where your time goes.
- **Find free time** within working hours, with a buffer around other events.
- **Create, edit and delete events**, including one occurrence or a whole repeating series.
- **Change many events at once**, all or nothing, with a preview first and undo afterwards.
- **Import and export `.ics` files**, including ones from Outlook and Teams.
- **Manage Apple Reminders** (on the Mac).
- **Answer invitations** (iCloud backend and remote connector).

The full list is in [Tools](https://github.com/oguz-kagan-gocmez-edu/applecal-mcp/blob/main/docs/tools.md).

## Stay in control

- `--read-only` removes every tool that changes something.
- `--read-only-calendars`, `--hidden-calendars` and `--only-calendars` limit [which calendars Claude can touch](https://github.com/oguz-kagan-gocmez-edu/applecal-mcp/blob/main/docs/setup.md#choosing-which-calendars-claude-can-touch).
- `--no-reminders` leaves Reminders out.

The Claude Desktop extension has the same options on its settings page.

## Privacy

The local server only talks to the calendar database on your Mac. It has no analytics and makes no network requests of its own. What a tool returns goes into your Claude conversation. See [what it runs and sends](https://github.com/oguz-kagan-gocmez-edu/applecal-mcp/blob/main/docs/privacy.md).

## Try it without a Mac

The in-memory backend serves a realistic fake week, which is handy with the [MCP Inspector](https://github.com/modelcontextprotocol/inspector):

```bash
npx @modelcontextprotocol/inspector uv run applecal-mcp --backend memory --demo
```

## Limitations and roadmap

- **No sending invitations.** Attendees can't be added or removed. Answering an invitation you received works on the iCloud (CalDAV) backend only.
- **Recurrence subset.** Repeat rules support daily, weekly (with weekdays), monthly and yearly frequency, with an interval and a count or until date. More complex rules created in Calendar.app (for example "last Friday of the month") are reported in simplified form.
- **Reminders are macOS only.** Repeating reminders are shown but their rules can't be edited, and subtasks, tags, locations and early alerts aren't covered.
- **Remote connector is self-hosted.** Each person runs their own copy (a free Cloudflare Worker or a server). A shared, multi-user service listed in Claude's connector directory would need encrypted per-user credential storage and Anthropic's review.

## Documentation

- [Setup](https://github.com/oguz-kagan-gocmez-edu/applecal-mcp/blob/main/docs/setup.md): every install method, options, and moving from the old package names
- [Tools](https://github.com/oguz-kagan-gocmez-edu/applecal-mcp/blob/main/docs/tools.md): what each tool does and how it behaves
- [macOS permissions](https://github.com/oguz-kagan-gocmez-edu/applecal-mcp/blob/main/docs/macos-permissions.md): fixing calendar access
- [Remote connector](https://github.com/oguz-kagan-gocmez-edu/applecal-mcp/blob/main/docs/remote-connector.md): Claude on the web and phone
- [Privacy](https://github.com/oguz-kagan-gocmez-edu/applecal-mcp/blob/main/docs/privacy.md): what runs, and what leaves your Mac
- [How it works](https://github.com/oguz-kagan-gocmez-edu/applecal-mcp/blob/main/docs/architecture.md): architecture and design decisions
- [Contributing](https://github.com/oguz-kagan-gocmez-edu/applecal-mcp/blob/main/CONTRIBUTING.md): tests, builds and release checks
- [Changelog](https://github.com/oguz-kagan-gocmez-edu/applecal-mcp/blob/main/CHANGELOG.md) and [security policy](https://github.com/oguz-kagan-gocmez-edu/applecal-mcp/blob/main/SECURITY.md)

## License

MIT © Oğuz Kağan Göçmez. This is an unofficial project and isn't affiliated with Apple.
