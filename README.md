# DumbDeck

**Turn any phone or tablet into a macro pad — no hardware required.**

Press a button on your browser, trigger a keyboard shortcut on your desktop. Works over your local Wi-Fi network. No cloud, no subscription, no special hardware.

---

## Screenshots

**Dashboard** — drag-and-drop button editor with system key library and hotkey recorder

![Dashboard](images/dashboard.png)

**Hub UI** — mobile-optimized button grid served directly by the hub, works on any browser

![Hub UI](images/hub.png)

**Listener** — system tray desktop app, shows connection status and activity log

<img src="images/listener.png" width="380" alt="Listener" />

---

## How it works

```
┌─────────────────────────────────┐
│   Phone / Tablet / Browser      │
│   dumbdeck-dashboard            │
│   (button grid + admin panel)   │
└──────────────┬──────────────────┘
               │  WebSocket  (local network)
               ▼
┌──────────────────────────────────┐
│   dumbdeck-hub                   │
│   Node.js / Fastify              │
│   • WebSocket broker             │
│   • Serves built-in mobile UI   │
│   • Persists button config       │
└──────────────┬───────────────────┘
               │  WebSocket  (local network)
               ▼
┌──────────────────────────────────┐
│   dumbdeck-listener              │
│   Tauri 2 desktop app            │
│   • Runs in system tray          │
│   • Simulates keypresses on OS   │
└──────────────────────────────────┘
```

1. **Hub** starts on any machine on your network and begins listening
2. **Listener** runs on the machine that should receive keystrokes, connects to the hub
3. **Dashboard** opens on any browser (phone, tablet, laptop), connects to the hub
4. You press a button → hub receives it → forwards to listener → listener fires the shortcut on the OS

---

## Repositories

| Repo | What it does | Tech |
|---|---|---|
| [dumbdeck-hub](https://github.com/cgdsyldrm/dumbdeck-hub) | WebSocket relay server, serves the mobile button UI, stores button config | Node.js, Fastify, React |
| [dumbdeck-dashboard](https://github.com/cgdsyldrm/dumbdeck-dashboard) | Full-featured browser client with button grid and drag-and-drop admin panel | React, TypeScript, Vite |
| [dumbdeck-listener](https://github.com/cgdsyldrm/dumbdeck-listener) | Desktop app that receives key events and simulates keypresses on the OS | Tauri 2, Rust |

---

## Quick Start

### 1 — Start the hub

```bash
git clone https://github.com/cgdsyldrm/dumbdeck-hub.git
cd dumbdeck-hub
npm install
npm start
```

The hub starts at `http://0.0.0.0:3000`. Open `http://<your-ip>:3000` on your phone — the built-in button UI loads immediately.

### 2 — Install and run the listener

Download the latest release for your platform from [dumbdeck-listener releases](https://github.com/cgdsyldrm/dumbdeck-listener/releases).

- **macOS** — open the `.dmg`, drag to Applications, grant **Accessibility** permission in System Settings
- **Windows** — run the `.msi` installer
- **Linux** — install the `.deb` / `.AppImage`

Open the app from the tray, enter the hub's IP and port, click **Connect**.

### 3 — Open the dashboard (optional)

The hub already serves a mobile-optimized button UI at `http://<hub-ip>:3000`.

For the full dashboard with an advanced admin panel:

```bash
git clone https://github.com/cgdsyldrm/dumbdeck-dashboard.git
cd dumbdeck-dashboard
npm install
npm run build && npm run preview
```

Open the dashboard in your browser. On first visit, enter the hub's IP and port — it's saved and never asked again.

---

## Components in detail

### dumbdeck-hub

The hub is the only component that needs to be reachable from all devices on the network. Everything else connects to it.

- Manages three WebSocket rooms: `button_ui` (phone/tablet clients), `admin` (config editors), `desktop` (the listener)
- When a button is triggered, it looks up the key combo from `config.json` and broadcasts a `key_event` to all connected listeners
- Exposes a REST API (`GET /api/config`, `PUT /api/config`) for programmatic config management
- Serves the built-in React button UI as static files — no separate build step needed for basic use

### dumbdeck-dashboard

A richer browser client intended for use on a desktop or tablet with more screen space.

- **Button page** — full-screen button grid, tap to fire shortcuts
- **Admin panel** — drag-and-drop reorder, add/delete buttons, inline label/key/description editing, hotkey recorder (press keys to record)
- Live syncs with the hub in real time; multiple dashboards can be open simultaneously
- Displays the hub address with a one-click copy button so you can paste it directly into the listener setup screen

### dumbdeck-listener

A lightweight Tauri 2 app that lives in the system tray and receives key events from the hub.

Key simulation uses a platform-native fallback chain to maximize reliability:

| Platform | Primary | Fallback |
|---|---|---|
| macOS | enigo (CGEventPost) | osascript (System Events) |
| Windows | enigo (SendInput) | — |
| Linux X11 | enigo (XTestFakeKeyEvent) | xdotool |
| Linux Wayland | enigo | xdotool → ydotool |

---

## Key format

Button shortcuts are stored as `+`-separated strings in the hub's `config.json`:

```
ctrl+shift+t        Control + Shift + T
cmd+space           Command + Space  (macOS)  /  Win + Space  (Windows)
volumeup            Raise system volume
playpause           Play / pause media
f5                  F5
a                   Unicode character 'a'
```

> **Note on `cmd` / `meta` / `super` / `win`:** these all map to the same platform key — Command on macOS, the Windows key on Windows, Super on Linux.

---

## WebSocket protocol

Any WebSocket client can integrate with the hub. Connect to `ws://<hub-ip>:3000`, then send:

```json
{ "event": "join_room", "data": { "role": "button_ui" } }
```

Roles: `button_ui`, `admin`, `desktop`

To trigger a button:

```json
{ "event": "trigger_key", "data": { "buttonId": "button1" } }
```

The hub emits these events to connected clients:

| Event | When |
|---|---|
| `config_loaded` | On connect — full current config |
| `config_updated` | After any config change — full updated config |
| `listener_status` | When the desktop listener connects or disconnects |
| `key_event` | When a key is triggered — `{ type: "key_event", key: "ctrl+shift+t" }` |

See [dumbdeck-hub](https://github.com/cgdsyldrm/dumbdeck-hub#websocket-protocol) for the full protocol reference.

---

## Platform support

| Feature | macOS | Windows | Linux |
|---|---|---|---|
| Listener app | ✓ | ✓ | ✓ |
| Key simulation | ✓ | ✓ | ✓ (X11 + Wayland) |
| Hub server | ✓ | ✓ | ✓ |
| Dashboard | Any browser | Any browser | Any browser |
| Media keys | ✓ | ✓ | ✓ |

---

## Roadmap

- [ ] Listener auto-reconnect to hub on network change
- [ ] Multiple button pages / profiles in the dashboard
- [ ] Hub auto-discovery via mDNS (skip manual IP entry)
- [ ] Button icons (image upload)
- [ ] Listener launch on system startup
- [ ] Mobile app (iOS / Android) via Capacitor

---

## Contributing

Each component lives in its own repository. Open issues and pull requests there:

- Bug in key simulation → [dumbdeck-listener](https://github.com/cgdsyldrm/dumbdeck-listener/issues)
- Bug in the admin panel or button UI → [dumbdeck-dashboard](https://github.com/cgdsyldrm/dumbdeck-dashboard/issues)
- Bug in the hub or WebSocket protocol → [dumbdeck-hub](https://github.com/cgdsyldrm/dumbdeck-hub/issues)
- Architecture question or cross-repo discussion → open an issue here

---

## License

MIT
