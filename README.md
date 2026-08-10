<p align="center">
  <img src="docs/images/social-tile.png" alt="PageBuilder" width="280" />
</p>

# PageBuilder

**Terracraft Studio** — a desktop app for creating beautiful pages. Your way.

Build on a visual canvas, refine in code when you need precision, and ship production-ready HTML, PDF, or ZIP — all on your machine.

<p align="center">
  <img src="docs/images/hero-brand.png" alt="PageBuilder desktop app — craft beautiful pages with total freedom" width="900" />
</p>

**[Download the latest installer →](https://github.com/dgrantfbb/PageBuilder-Releases/releases/latest)**

> **Source code is not published here.** This repository hosts installers, release notes, and product docs only.

---

## Crafted for focus & flow

PageBuilder is a local-first visual page builder (Electron + React). Design freely with sections, text, images, buttons, and layout tools — then preview across breakpoints and export when you’re ready.

<p align="center">
  <img src="docs/images/desk-lifestyle.png" alt="PageBuilder on the desktop — focus and flow" width="900" />
</p>

- **Visual canvas** — pages, layers, elements, styles, and assets in one workspace  
- **Design freedom** — style every detail without fighting a rigid template  
- **Private by design** — your files and projects stay on your machine  

---

## Visual canvas ↔ code mode

Every change stays in sync. Design visually, drop into code when you want full control, and keep a clean path from concept to deployment.

<p align="center">
  <img src="docs/images/visual-meets-code.png" alt="Visual canvas connected to code mode" width="900" />
</p>

| | |
|---|---|
| **Real-time sync** | Every change, everywhere |
| **Design freely** | Build experiences visually |
| **Clean output** | Export semantic, production-ready code |
| **Built to scale** | From concept to deployment |

---

## How to use

1. **Install** — download the latest release for your platform (see [Download](#download)).
2. **Create or open a project** — start a page and build with Sections, Text, Image, Button, Icon, Video, Spacer, Divider, and more.
3. **Edit with intent** — select an element, refine Content and Style in the inspector, and preview Desktop / Tablet / Mobile.
4. **Export & ship** — turn a finished page into production-ready assets in a click.

<p align="center">
  <img src="docs/images/export-ship.png" alt="Export HTML, PDF, or ZIP and ship with confidence" width="900" />
</p>

Supported export formats include **HTML**, **PDF**, and **ZIP**.

---

## AI partners on your machine

PageBuilder works alongside **Cursor** or **LM Studio** via the [Model Context Protocol (MCP)](https://modelcontextprotocol.io). Plan, create, and refine together — without sending your project to a cloud builder.

<p align="center">
  <img src="docs/images/ai-mcp-tandem.png" alt="PageBuilder and Cursor AI / MCP working in tandem" width="900" />
</p>

| | |
|---|---|
| **On your machine** | Your files, your workflow, your control |
| **AI as a partner** | Collaborate, iterate, and ship faster |
| **Private by design** | Local-first. Your data stays with you |

```mermaid
flowchart LR
  User[User]
  PB[PageBuilder_app]
  Cursor[Cursor_or_LMStudio]
  McpJson[mcp.json]
  McpServer[mcp_pagebuilder_server]
  User --> PB
  User --> Cursor
  Cursor --> McpJson
  McpJson --> McpServer
  McpServer -->|"Remote_loopback"| PB
```

When **Remote** is enabled in PageBuilder, your MCP host talks to the running app over **localhost only**. The agent can inspect the open page, suggest changes, and apply surgical edits — while you stay in control of Accept / Reject and undo.

---

## Configure `mcp.json`

The MCP **stdio server** ships with the PageBuilder toolkit/source (`tools/mcp-pagebuilder`), not with this releases repository. You need **Node.js**, that package installed (`npm install` in `tools/mcp-pagebuilder`), and a running PageBuilder app.

### 1. Enable Remote in PageBuilder

Open PageBuilder → enable **Remote** in the toolbar. Copy the control URL and token from the Remote panel (typically something like `http://127.0.0.1:38471`).

If you leave `PAGEBUILDER_CONTROL_URL` and `PAGEBUILDER_CONTROL_TOKEN` unset, the MCP server can auto-discover a running session via `.pagebuilder/session.json` while Remote is on. **Environment variables always win** when set.

### 2. Add the server to Cursor or LM Studio

Merge a `pagebuilder` entry into your Cursor or LM Studio MCP config (user or project `mcp.json`). Adjust paths for your machine:

```json
{
  "mcpServers": {
    "pagebuilder": {
      "command": "node",
      "args": ["/path/to/PageBuilder/tools/mcp-pagebuilder/server.js"],
      "env": {
        "PAGEBUILDER_ROOT": "/path/to/PageBuilder",
        "PAGEBUILDER_CONTROL_URL": "http://127.0.0.1:38471",
        "PAGEBUILDER_CONTROL_TOKEN": "<paste from PageBuilder Remote panel>"
      }
    }
  }
}
```

### 3. Environment variables

| Variable | Purpose |
|----------|---------|
| `PAGEBUILDER_ROOT` | Absolute path to the PageBuilder toolkit/source root |
| `PAGEBUILDER_HANDOFF_ROOT` | Optional second directory for handoff JSON outside the clone |
| `PAGEBUILDER_CONTROL_URL` | Loopback base URL only (`http://127.0.0.1` or `http://localhost`) — no `/v1/intent` suffix |
| `PAGEBUILDER_CONTROL_TOKEN` | Token from the Remote panel (`read` / `write` / `admin` scope) |

Keep the control token **out of git**. Remote listens on loopback only.

### 4. Verify the connection

1. Restart MCP in Cursor (or reload LM Studio tools).
2. Open a project and page in PageBuilder with Remote enabled.
3. Call `pagebuilder_get_capabilities` (or hit `GET /v1/health` on the control URL).

You should see a matching protocol version, `reachable: true`, and — once a page is open — a non-null `currentPageId`. From there you can list pages, inspect selection, compose section starters, and apply element edits through the agent.

---

## Download

See [Releases](https://github.com/dgrantfbb/PageBuilder-Releases/releases/latest) for the latest installer.

## System requirements

- Windows 10/11 (64-bit) for `.exe` builds
- macOS / Linux builds when published (see release assets)

## Updates

Packaged installs check for updates automatically (and via Help → **Check for updates**) against this repository’s GitHub Releases feed (`latest.yml`).

You can always download and run the latest installer from [Releases](https://github.com/dgrantfbb/PageBuilder-Releases/releases/latest) as a fallback.

## License

MIT — see [LICENSE](LICENSE).
