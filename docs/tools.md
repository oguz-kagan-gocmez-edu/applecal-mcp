# Tools

Every tool the server offers. *Read* tools never change anything; Claude can ask you before running *write* and *destructive* ones.

| Tool | What it does | Kind |
|---|---|---|
| `get_time_context` | Current local date, time and time zone, so "next Friday" resolves correctly | read |
| `list_calendars` | Calendars with account, colour and whether they're writable | read |
| `list_events` | Events in a range, with recurring events expanded into occurrences | read |
| `search_events` | Case-insensitive search across title, location and notes; all terms must match | read |
| `get_event` | Full details, including attendees and repeat rule | read |
| `agenda` | A day (or up to 14) in one call: what's on now and next, all-day items, busy minutes, free gaps left, overlaps and unanswered invitations | read |
| `find_conflicts` | Double bookings: pairs of events that overlap and both take the time | read |
| `calendar_stats` | Where the time goes in a range: busy time per day and weekday, in and out of working hours, per calendar, and the titles that take the most time | read |
| `find_duplicates` | Events that look like copies of each other (same title, start and end), across calendars; copied repeating series come back as one group | read |
| `export_ics` | A date range as iCalendar (.ics) text, to share or move to another app; repeating events come out as one event per occurrence | read |
| `import_ics` | Add the events from .ics text, skipping ones already in the calendar; the whole import is one undoable change, and anything it can't represent exactly is listed with the reason. `dry_run` previews it first. Outlook and Teams files work too: Windows time-zone names are mapped to real zones, and Teams, Zoom, Meet and Webex join links become the event's URL | write |
| `find_free_slots` | Gaps of at least *N* minutes within working hours, with an optional buffer around other events, skipping weekends if you want | read |
| `create_event` | Timed or all-day events, with alarms, URL and repeat rules | write |
| `update_event` | Partial edits. Recurring events take `span`: `this`, `future` or `all` | write |
| `delete_event` | Delete one occurrence, this and later ones, or the whole series | destructive |
| `apply_changes` | Up to 25 creates, updates and deletes in one go, all-or-nothing: everything is checked first, and a failure part-way rolls back the rest. `dry_run` shows the result without changing anything | destructive |
| `undo_change` | Undo the latest change (or one picked from `list_changes`), including a whole batch | destructive |
| `list_changes` | Recent changes made through the server, and whether each can be undone | read |
| `respond_to_invitation` | Accept, decline or tentatively accept an invitation, for the whole series or one occurrence (iCloud/CalDAV backend only) | write |
| `list_reminder_lists` | Your Apple Reminders lists (macOS only) | read |
| `list_reminders` | Open, completed or all reminders, soonest due first, with `overdue` marked; filter by list, due date or words | read |
| `create_reminder` | Add a reminder with an optional due date or date and time, notes and priority | write |
| `update_reminder` | Change title, notes, due date, priority or list; mark done or not done | write |
| `complete_reminder` | Tick a reminder off (or back on) | write |
| `delete_reminder` | Delete a reminder | destructive |

## How they behave

- **Free/busy that matches reality.** Free time, busy minutes and conflicts ignore all-day events, events marked *free*, canceled events and invitations you declined. Invitations you haven't answered still count as busy, and `agenda` lists them separately.
- **Tool annotations.** Each tool is marked read-only or destructive, so clients can ask you before they change anything.
- **Read-only mode.** `--read-only` (or `APPLE_CALENDAR_READ_ONLY=1`, or the switch in the extension's settings) runs the server without the write tools at all.
- **Preview first.** `apply_changes` and `import_ics` take `dry_run`: the same checks as the real call (including read-only and unknown calendars), and the events as they would look, without writing anything. Claude is told to show the preview before larger changes.
- **Answer invitations.** On the iCloud (CalDAV) backend and the remote connector, `respond_to_invitation` sets your reply and iCloud tells the organizer. It needs the sign-in name to be the email address the invitation was sent to. EventKit gives apps no way to reply, so on the Mac backend the tool is not offered; answer in the Calendar app there. Replies are not in the undo log, because the organizer has already been told.
- **Reminders, on the Mac.** The reminder tools use Apple Reminders through EventKit, with their own macOS permission that is asked for only the first time a reminder tool is used. A due time also sets an alert then, as the Reminders app does. iCloud doesn't serve reminders over CalDAV any more, so the CalDAV backend and the remote connector don't offer these tools. Reminder changes are not in the undo log. `--no-reminders` (or `APPLE_CALENDAR_NO_REMINDERS=1`) leaves the tools out, and the per-calendar access options apply to reminder lists by id or title too.
- **Undo that won't clobber anything.** Every write is logged with the event before and after. Undo restores it exactly, or refuses: if the event was edited again since, or if the change can't be reversed exactly (edits to several occurrences of a repeating event, a deleted occurrence, a deleted invitation whose invites can't be resent). The log keeps the last 50 changes, in memory on your Mac.
- **Per-calendar access.** Mark calendars read-only, or hide them from Claude entirely. See [Choosing which calendars Claude can touch](setup.md#choosing-which-calendars-claude-can-touch).
- **Prompt-injection hygiene.** The server tells the model that event text is untrusted data. Anyone who sends you an invite controls that text.
- **Typed output.** Every tool returns JSON with a published output schema, generated from pydantic models.
