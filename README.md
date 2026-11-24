# appdata-sweep

Read-only first pass over `%LOCALAPPDATA%`, `%APPDATA%` and `%TEMP%` that reports what is stale and how much space it holds. Deletion is a separate, explicit step.

## Why report-only first

Caches look disposable until an app decides to rebuild them from the network on next start. This tool prints last-write time, size and owner app for each candidate, so the decision stays with the user.

## Usage

```
appdata-sweep scan                      # table of candidates, nothing deleted
appdata-sweep scan --older-than 90d     # only items untouched for 90+ days
appdata-sweep scan --json > report.json
appdata-sweep clean --from report.json  # deletes exactly the reported paths
```

## Defaults

- Candidates: folders under `%LOCALAPPDATA%` and `%TEMP%` older than 60 days, plus `%LOCALAPPDATA%\Temp`.
- Skips: `Packages`, `Microsoft`, and anything containing a `.lock` file.
- Reports top 40 by size.

## Safety

`clean` only removes paths present in the report file and re-checks the path is still under an allowed root. No wildcard deletion, no registry writes.

## Requirements

Windows 10/11. Single binary, no runtime needed.

## License

MIT
