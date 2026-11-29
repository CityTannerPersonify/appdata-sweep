## Report fields

| Field | Meaning |
|---|---|
| Path | folder under an allowed root |
| Size | recursive size, bytes |
| LastWrite | newest write inside the folder |
| App | guessed owner from folder name |
| Safe | no `.lock` file and older than threshold |

## Thresholds

Default 60 days for `%LOCALAPPDATA%`, 14 days for `%TEMP%`. Override with `--older-than`.
