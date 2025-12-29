# MCP-Powered Open Interpreter Aliases

## Installation Complete! ✅

Custom diagnostic aliases have been installed that combine **Open Interpreter** with the **Linux MCP Server** for powerful system diagnostics.

## Location

- **Script**: `~/.config/open-interpreter/mcp_diagnostics.sh`
- **Auto-loaded**: Added to `~/.bashrc` and `~/.zshrc`

## Available Commands

### 🏥 System Health

| Command | Description |
|---------|-------------|
| `oi-health` | Full system health check (info, memory, disk) |
| `oi-report` | Comprehensive diagnostic report with all metrics |

### 💻 System Information

| Command | Description |
|---------|-------------|
| `oi-hw` | Hardware information (CPU, PCI, USB, DMI) |
| `oi-cpu` | CPU details and current load |
| `oi-mem` | Memory usage (RAM + swap) |
| `oi-disk` | Disk space usage |

### 🔧 Services & Processes

| Command | Description |
|---------|-------------|
| `oi-services` | List all systemd services (highlight failures) |
| `oi-svc <name>` | Check specific service status |
| `oi-svc-logs <name> [lines]` | Get service logs (default 50 lines) |
| `oi-procs` | Running processes sorted by resource usage |

### 📋 Logs & Diagnostics

| Command | Description |
|---------|-------------|
| `oi-logs` | Recent journal errors/warnings (50 lines) |

### 🌐 Network

| Command | Description |
|---------|-------------|
| `oi-net` | Active network connections |
| `oi-ifaces` | Network interface details |
| `oi-ports` | Listening ports and services |

### 🎮 GPU

| Command | Description |
|---------|-------------|
| `oi-gpu` | GPU status (temp, power, VRAM) |

### 📁 Files

| Command | Description |
|---------|-------------|
| `oi-ls [path]` | List directory contents via MCP |
| `oi-cat <file>` | Read file contents via MCP |

### ℹ️ Help

| Command | Description |
|---------|-------------|
| `oi-mcp-help` | Show this help message |

## Usage Examples

### Quick Health Check
```bash
oi-health
# Shows: system info, memory status, disk usage via MCP
```

### Check Specific Service
```bash
oi-svc nginx
# Gets detailed nginx service status via MCP
```

### Get Service Logs
```bash
oi-svc-logs sshd 100
# Shows last 100 sshd log entries via MCP
```

### Network Diagnostics
```bash
oi-net          # Active connections
oi-ports        # Listening ports
oi-ifaces       # Interface details
```

### Comprehensive Report
```bash
oi-report
# Full diagnostic: system info, memory, processes, errors, failed services
```

### Check Disk Space
```bash
oi-disk
# Shows disk usage, highlights filesystems >80% full
```

### GPU Monitoring
```bash
oi-gpu
# Temperature, power, VRAM usage
```

## How It Works

Each alias runs `oi-batch` with a pre-configured prompt that:

1. Imports the MCP bridge from `~/.config/open-interpreter/mcp_bridge.py`
2. Calls the appropriate MCP function (e.g., `sync_get_system_info()`)
3. Open Interpreter executes the Python code
4. Returns structured, reliable output from the Linux MCP Server

## Benefits

✅ **Structured Data** - MCP provides consistent, parseable output
✅ **Reliable** - All 20 MCP tools tested and working
✅ **Fast** - Pre-configured commands, no manual scripting
✅ **Smart** - Open Interpreter adds AI-powered analysis
✅ **Remote-Ready** - MCP supports SSH for remote systems

## Behind the Scenes

When you run `oi-health`, Open Interpreter executes:

```python
import sys
sys.path.insert(0, '/home/hashcat/.config/open-interpreter')
from mcp_bridge import sync_get_system_info, sync_get_memory_info

print("System Info:")
print(sync_get_system_info())

print("\nMemory Status:")
print(sync_get_memory_info())

# Plus disk usage via MCPBridge async call
```

## Advanced Usage

### Combine with Other Tools
```bash
# Get failed services and analyze with OI
oi-services

# Check logs and ask OI to explain errors
oi-logs

# Monitor GPU and get OI recommendations
oi-gpu
```

### Custom Queries
```bash
# Use OI normally, but import MCP when needed
oi "Use MCP bridge to check if docker is running, then analyze container resource usage"
```

## Troubleshooting

### If llama-server isn't running:
```bash
sudo systemctl start llama-server
# Wait ~15 seconds for model to load
oi-health  # Should work now
```

### If commands aren't found:
```bash
source ~/.config/open-interpreter/mcp_diagnostics.sh
# Or open a new terminal
```

### Manual MCP Access
```python
# In any Python script or OI session:
import sys
sys.path.insert(0, '/home/hashcat/.config/open-interpreter')
from mcp_bridge import *

# Use any sync_* function
print(sync_get_system_info())
```

## What's Installed

```
~/.config/open-interpreter/
├── mcp_bridge.py           # Python bridge to MCP server
└── mcp_diagnostics.sh      # Shell aliases (this file)

~/.bashrc                    # Auto-loads mcp_diagnostics.sh
~/.zshrc                     # Auto-loads mcp_diagnostics.sh

~/TheRock/
├── LINUX_MCP_SERVER_SETUP.md              # MCP server docs
├── MCP_OPEN_INTERPRETER_INTEGRATION.md    # Integration guide
└── MCP_OI_ALIASES.md                      # This file
```

## Next Steps

1. **Try it out**: Run `oi-health` to test
2. **Explore**: Run `oi-mcp-help` anytime
3. **Customize**: Edit `~/.config/open-interpreter/mcp_diagnostics.sh` to add your own aliases
4. **Share**: These commands work on any Fedora/RHEL system with MCP + OI installed

## Summary

You now have **18 custom commands** that combine:
- 🤖 **Open Interpreter** - AI-powered code execution
- 🛠️ **Linux MCP Server** - Structured system diagnostics
- 🚀 **Instant access** - No manual scripting needed

**Just type the command and get intelligent diagnostics!** 🎯
