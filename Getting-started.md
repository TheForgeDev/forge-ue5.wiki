# Getting Started

## Requirements

- Claude Pro or higher account
- Python 3.8+ (for MCP server)
- Claude Desktop (for MCP integration)

---

## Option 1 — Claude Projects (No Installation)

The simplest way to use Forge. No MCP server needed.

### Steps

**1. Create a Claude Project**
Go to [claude.ai](https://claude.ai) → Projects → New project

**2. Add the system prompt**
Open `system_prompt/UE5_DevAgent_SystemPrompt_v1.3_EN.md` from the repo.
Copy the entire contents → paste into the project's **Instructions** field.

**3. Start chatting**
No files need to be uploaded. Forge will load knowledge modules on demand via MCP.

**First message — give Forge your context:**
```
UE5 version: 5.4
Platform: Windows PC
Project type: multiplayer game
Experience level: intermediate C++, 2 years UE5
```

### Token Usage (Claude Projects)
- Base: ~5K tokens (system prompt only)
- Per question: ~5K tokens (one knowledge module loads on demand)
- Much more efficient than uploading all 30 files upfront (~150K tokens)

---

## Option 2 — MCP Server (Editor Integration)

Connects Forge directly to your UE5 editor. Forge reads logs and files automatically — no copy-paste.

### Step 1 — Clone the repo
```bash
git clone https://github.com/TheForgeDev/forge-ue5
cd forge-ue5
```

### Step 2 — Install dependencies
```bash
pip install mcp httpx
```
If `pip` is not found, use:
```bash
py -m pip install mcp httpx
```

### Step 3 — Enable Remote Control API in UE5
```
Edit → Plugins → Remote Control API → Enable → Restart Editor
```

### Step 4 — Configure Claude Desktop

Open the config file:
- **Windows:** `%APPDATA%\Claude\claude_desktop_config.json`
- **macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`

If the file does not exist, create the `Claude` folder first:
```bash
# Windows
mkdir "%APPDATA%\Claude"
```

Paste this config (update paths for your system):
```json
{
  "mcpServers": {
    "forge-ue5": {
      "command": "py",
      "args": ["C:\\forge-ue5\\server.py"],
      "env": {
        "UE_PROJECT_PATH": "C:\\MyUE5Project"
      }
    }
  }
}
```

> **macOS / Linux:** Use `python3` instead of `py`, and forward slashes in paths.

### Step 5 — Restart Claude Desktop

Close Claude Desktop completely (including system tray) and reopen it.

### Step 6 — Verify connection

In Claude Desktop, click **+** → **Connectors** → forge-ue5 should appear.

Or start a conversation and type:
```
get_project_info
```
Forge will report the UE5 version and project path if connected.

---

## Configuration Options

| Environment Variable | Default | Description |
|---|---|---|
| `UE_PROJECT_PATH` | (empty) | Path to your .uproject folder |
| `UE_HOST` | `localhost` | Remote Control API host |
| `UE_PORT` | `30010` | Remote Control API port |

---

## First Conversation

Once set up, introduce your project:

```
UE5 version: 5.4
Project type: multiplayer action game
My character uses GAS for abilities
Current problem: ability activates on server but client doesn't see the effect
```

Forge will load the GAS knowledge module and diagnose the issue.

---

## Works with Other AI Tools

`server.py` is a standard MCP server and works with any MCP-compatible client:

| Client | Config location |
|---|---|
| Claude Desktop | `%APPDATA%/Claude/claude_desktop_config.json` |
| Cursor | `.cursor/mcp.json` in project root |
| Windsurf | `~/.config/windsurf/mcp.json` |
| VS Code (Copilot) | `.vscode/mcp.json` |

> Note: Knowledge modules and session memory work best with Claude, which understands the Forge system prompt context.
