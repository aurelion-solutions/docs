# Engineering Studio — Configuration

Reference for the Engineering Studio VS Code extension settings. All
keys live under the `aurelion.engineeringStudio.*` namespace and can be
edited in **Settings → Extensions → Aurelion Engineering Studio**, or
directly in `settings.json`.

For the commands and views reference, see [Engineering Studio — Commands and Views](engineering-studio.md).
For diagnosing failed loads, see [Engineering Studio troubleshooting](../guides/engineering-studio-troubleshooting.md).

## Settings

| Key | Type | Default | Purpose |
|-----|------|---------|---------|
| `aurelion.engineeringStudio.backplane` | object | one backplane, `local`, at `http://localhost:8000` | The backplanes the extension knows and the one it talks to. `backplanes` gives each one a name, a `url` and, optionally, an `issuer` — where a person signs in to it; `current_backplane` is the name of the one in use. Switch with **Aurelion: Switch backplane** or from the status bar. |
| `aurelion.engineeringStudio.logStreamPollMs` | number | `2500` | Polling interval for the application log stream, in milliseconds. Minimum effective value: `500`. |
| `aurelion.engineeringStudio.refreshIntervalMs` | number | `0` | Auto-refresh interval for the Applications tree, in milliseconds. `0` disables auto-refresh (manual only). Positive values below `5000` are clamped up to `5000`. |

## Behaviour on change

- `backplane` — change reads the trees and open panels again from the backplane in use, resets the log-stream cursor, and fetches the workflow schema from `/.well-known/workflow-schema.json` (see [Workflow YAML editing](engineering-studio.md#workflow-yaml-editing)).
- `logStreamPollMs` — change restarts the log streamer's tick on the new cadence.
- `refreshIntervalMs` — change takes effect on the next tick; `0` halts the auto-refresh timer entirely.

## Example `settings.json`

```jsonc
{
  "aurelion.engineeringStudio.backplane": {
    "current_backplane": "dev",
    "backplanes": {
      "local": { "url": "http://localhost:8000" },
      "dev": { "url": "http://backplane.dev.internal:8000" }
    }
  },
  "aurelion.engineeringStudio.logStreamPollMs": 1500,
  "aurelion.engineeringStudio.refreshIntervalMs": 15000
}
```
