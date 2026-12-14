# Privacy – PodLink

**PodLink collects no personal data and never connects to the internet.** There is no account, no ads and no
analytics. Everything stays on your PC.

## What data PodLink processes

| Data | Why | Where |
|---|---|---|
| Bluetooth signals of nearby headphones (model, battery level, charging state, ear sensor, signal strength) | Battery display, ear detection, recognizing only your own headphones | In memory only |
| Name and model of your paired headphones (from Windows) | Name shown in the app | In memory only |
| Settings (e.g. autostart, theme, language, custom device names) | Remembering your settings | `%LOCALAPPDATA%\PodLink\settings.json` |
| Battery history of your devices (battery level and time, up to 10 days) | Chart under “Battery” | `%LOCALAPPDATA%\PodLink\battery-history.json` |
| Technical log | Troubleshooting | `%LOCALAPPDATA%\PodLink\Logs` (about 2 MB at most) |
| Only if you turn on “Announce notifications” (Store version): app name, title and text of new Windows notifications | Reading them aloud through your headphones while you wear them | In memory only – never stored or sent |

## Sharing

PodLink does not share any data with anyone.

## Permissions

- **Bluetooth:** to receive the headphones’ signals and to connect them.
- **Autostart:** so PodLink starts in the background when you sign in (can be turned off).
- **Media control:** to pause and resume music for ear detection.
- **Notifications (Store version, optional):** only for “Announce notifications”. Windows asks you first; you can turn
  it off in PodLink or under Windows Settings → Privacy → Notifications.

## Deleting

Uninstalling PodLink removes its settings, battery history and log. To do it by hand, delete the folder
`%LOCALAPPDATA%\PodLink`.

---

Deutsch: [DATENSCHUTZ.md](DATENSCHUTZ.md)
