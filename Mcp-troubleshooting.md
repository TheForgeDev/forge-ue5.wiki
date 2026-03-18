# MCP Troubleshooting

## forge-ue5 not appearing in Claude Desktop

**Check 1 — Config file location**

The config must be at the exact path:
- Windows: `%APPDATA%\Claude\claude_desktop_config.json`
- macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`

Verify it exists:
```bash
# Windows
type "%APPDATA%\Claude\claude_desktop_config.json"
```

**Check 2 — JSON syntax**

The config must be valid JSON. A single missing comma or bracket breaks it.
Copy this exactly:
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

**Check 3 — Full restart**

Claude Desktop must be fully closed — including the system tray icon. Right-click the tray icon → Quit, then reopen.

**Check 4 — Python command**

If `py` doesn't work, find your Python executable:
```bash
where python
where py
where python3
```
Use whichever path is found in the `command` field.

---

## Tools appear but always return errors

**"Log directory not found. Set UE_PROJECT_PATH"**

`UE_PROJECT_PATH` is not set or points to the wrong folder.
It should point to the folder containing your `.uproject` file:
```json
"UE_PROJECT_PATH": "C:\\Users\\YourName\\Documents\\MyGame"
```
Not the Source/ subfolder — the root project folder.

**"Editor not reachable"**

1. UE5 editor must be open
2. Remote Control API plugin must be enabled: `Edit → Plugins → Remote Control API → Enable → Restart`
3. The editor must not be paused at a breakpoint

This only affects `get_project_info` — log reading tools work without the editor.

---

## `pip install mcp httpx` fails

**"`pip` is not recognized"**

Python is not installed or not on PATH.
Install Python from [python.org](https://python.org) — check **"Add Python to PATH"** during installation.

Then try:
```bash
py -m pip install mcp httpx
```

**"Permission denied"**

Run the terminal as Administrator, or add `--user`:
```bash
py -m pip install mcp httpx --user
```

---

## `read_knowledge` returns "Knowledge file not found"

The `knowledge/` folder must be in the same directory as `server.py`:
```
C:\forge-ue5\
├── server.py
├── knowledge\
│   ├── UE5_GAS_ErrorGuide_v1.0.md
│   └── ... (28 more files)
```

If you only downloaded `server.py`, download the full repo:
```bash
git clone https://github.com/TheForgeDev/forge-ue5
```

---

## Session memory not persisting

Session memory is stored in `.forge_session.json` next to `server.py`.

If it's not persisting:
1. Check write permissions on the `forge-ue5` folder
2. Check if `.forge_session.json` exists after a conversation
3. Antivirus software may be blocking file writes — add an exception for the folder

---

## server.py crashes on startup

Run it manually to see the error:
```bash
py C:\forge-ue5\server.py
```

Common causes:
- `mcp` not installed → `py -m pip install mcp httpx`
- Python version too old → requires Python 3.8+, check with `py --version`
- Syntax error in a local edit → restore from GitHub

---

## MCP works in Claude Desktop but not in Cursor/Windsurf

Each client has its own config file location:

**Cursor** — create `.cursor/mcp.json` in your project root:
```json
{
  "mcpServers": {
    "forge-ue5": {
      "command": "py",
      "args": ["C:\\forge-ue5\\server.py"],
      "env": { "UE_PROJECT_PATH": "C:\\MyUE5Project" }
    }
  }
}
```

**Windsurf** — `~/.config/windsurf/mcp.json`

**VS Code** — `.vscode/mcp.json` in workspace root

---

## Still stuck?

Open an issue on GitHub: [github.com/TheForgeDev/forge-ue5/issues](https://github.com/TheForgeDev/forge-ue5/issues)

Include:
- Your OS and Python version (`py --version`)
- The contents of your `claude_desktop_config.json` (remove personal paths)
- The error message from the terminal when running `py server.py` manually