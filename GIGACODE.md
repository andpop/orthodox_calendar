# Orthodox Calendar / Православный календарь

## Project Overview

Utility scripts for generating a weekly Orthodox Christian church service schedule combined with the daily saints' calendar. Data is fetched from the external canto.ru website (http://www.canto.ru/calendar/js/unicode.php).

Two implementations are provided:
- **Python** (`canto.py`) — interactive, prompts for start date (dd.mm.yyyy), generates a 7-day schedule (Monday→Sunday)
- **PowerShell** (`canto.ps1`) — Windows variant with hardcoded Monday or interactive input

Generated output: `table.html` — an HTML table suitable for embedding on a parish website.

## File Structure

| File | Description |
|------|-------------|
| `canto.py` | Python implementation (primary) |
| `canto.ps1` | PowerShell equivalent |
| `get-calendar.sh` | Shell wrapper that deletes old table, runs PowerShell script, opens result in `vim` |
| `table.html` | Generated output (weekly schedule table) |
| `posh_version/README.md` | Short Russian description of the PowerShell variant |

## Output Table Structure

```html
<table class="alignleft schedule">
  <tr>
    <td>Day of week + date (e.g. "Понедельник\n30 ноября")</td>
    <td>Saints & feasts (расписание богослужений)</td>
    <td>Service times</td>
  </tr>
</table>
```

- Sundays (`Суббота` in current data is actually Saturday) are marked with `class="red"`.
- Service times are hardcoded per day type:
  - Mon–Fri: `07:30 Часы. Божественная литургия` + `16:30 Вечернее богослужение`
  - Saturday: `08:00 Часы. Божественная литургия` + `16:30 Всенощное бдение`
  - Sunday: `08:00 Часы. Божественная литургия` + `16:30 Вечернее богослужение`

## Usage

### Python version (primary)
```bash
python3 canto.py
# Enter date: dd.mm.yyyy (e.g. 30.11.2025)
# After generation, opens table.html in nvim
```

Dependencies:
- Python 3
- `requests` library (`pip install requests`)

### PowerShell version
```bash
./posh_version/get-calendar.sh   # via WSL/WSA on Windows
# or directly:
pwsh canto.ps1
```

## Development Notes

- The canto.ru API returns JavaScript (`print_day` function), which both scripts parse with regex.
- Both implementations:
  1. Ask for a Monday date
  2. Loop 7 days ahead
  3. Fetch each day from canto.ru
  4. Parse the `print_day` function body to extract saints/feasts
  5. Append rows to `table.html`
- Russian locale is required for correct month/day names (`locale.setlocale(locale.LC_TIME, 'ru_RU.UTF-8')`).
- Hardcoded service times may need updating for different parishes or liturgical seasons.
- The regex `function\s+print_day\s*\(\s*\)\s*{([^}]*)}` assumes the function body has no nested braces — fragile if canto.ru changes their output format.

## Known Limitations

- **Fragile parsing**: Regex-based extraction of canto.ru response will break if canto.ru changes their JS format.
- **Hardcoded schedules**: Service times are not fetched from canto.ru — they are hardcoded.
- **Static output**: Only generates a basic HTML table — no CSS styling embedded.
- **Python only**: PowerShell version is legacy/alternate.
- **No tests**: No automated test coverage for parsing logic.
- **nvim dependency**: Python script opens `table.html` in `nvim` after generation.
