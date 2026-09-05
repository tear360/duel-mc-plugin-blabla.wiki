# Reports

The report system lets players flag rule-breakers and staff review them in a GUI or on Discord.

## Player side

```
/report <player> <reason...>
```

- Target must be online and not yourself.
- A report is created and a message with the report number is sent.
- Staff with the `duelplugin.admin.report` permission receive a notification in chat.
- If Discord is configured, the report is also posted as a **forum thread** (see [Discord Integration](Discord-Integration)).

There is no cooldown on `/report`.

## Staff side

### GUI

```
/da report
```

Opens the **Reports GUI**:

- One icon per report; open reports are yellow paper, closed are barriers.
- Click an **open** report to close it.
- The **"No reports"** placeholder is shown when the list is empty.

### Commands

```
/da report close <id>
/da report delete <id>
```

## Storage

Reports are stored in `plugins/DuelPlugin/reports.yml` under `reports.<id>` with `reporter`, `reported`, `reason`, `timestamp`, `status` (`open` / `closed`). IDs auto-increment.