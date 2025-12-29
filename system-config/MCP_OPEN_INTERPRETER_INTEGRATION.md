# MCP Bridge for Open Interpreter

## Overview

While **Open Interpreter has native MCP support in development**, I've created a **Python bridge** that lets you use the Linux MCP Server tools in Open Interpreter TODAY.

## Why Use This?

### Open Interpreter Computer API
- ❌ Many tools broken on Linux (screenshot, vision, browser)
- ✅ Direct code execution (Python/bash)
- ✅ UI automation (mouse, keyboard)

### Linux MCP Server (via Bridge)
- ✅ All 20 system diagnostic tools working
- ✅ Structured, reliable system queries
- ✅ Logs, services, processes, network, disk info

## Installation

The MCP bridge is installed at:
```
~/.config/open-interpreter/mcp_bridge.py
```

## Usage in Open Interpreter

### Method 1: Direct Import

```python
import sys
sys.path.insert(0, '/home/hashcat/.config/open-interpreter')
from mcp_bridge import (
    sync_get_system_info,
    sync_get_service_status,
    sync_get_journal_logs,
    sync_list_services,
    sync_get_memory_info,
    sync_get_network_connections,
    sync_list_processes
)

# Get system information
print(sync_get_system_info())

# Check a service
print(sync_get_service_status('nginx'))

# Get recent logs
print(sync_get_journal_logs(unit='sshd', lines=50))

# List all services
print(sync_list_services())

# Memory info
print(sync_get_memory_info())

# Network connections
print(sync_get_network_connections())

# Running processes
print(sync_list_processes())
```

### Method 2: Ask Open Interpreter

You can simply ask:

```bash
oi "Use the MCP bridge to check if any systemd services are failing"
oi "Check current memory usage using MCP"
oi "Show me recent journal errors via MCP"
```

Open Interpreter will figure out how to import and use the bridge.

## Available Functions

### System Information
- `sync_get_system_info()` - OS, kernel, uptime, boot time
- `sync_get_memory_info()` - RAM and swap usage
- `sync_list_processes()` - Running processes

### Services & Logs
- `sync_list_services()` - All systemd services
- `sync_get_service_status(service_name)` - Service details
- `sync_get_journal_logs(unit=None, lines=50)` - Journal logs

### Network
- `sync_get_network_connections()` - Active network connections

### Advanced Usage (Async)

For advanced use, you can use the async API directly:

```python
import asyncio
from mcp_bridge import MCPBridge

async def check_multiple_services():
    async with MCPBridge() as mcp:
        # List all available tools
        tools = await mcp.list_tools()
        print(f"Available tools: {len(tools)}")

        # Call any tool
        result = await mcp.call_tool("get_cpu_information")
        print(result)

asyncio.run(check_multiple_services())
```

## Comparison: Native vs MCP Bridge

### Native Open Interpreter (Bash)
```python
import subprocess
result = subprocess.run(['systemctl', 'status', 'nginx'],
                       capture_output=True, text=True)
print(result.stdout)
```

### MCP Bridge
```python
from mcp_bridge import sync_get_service_status
print(sync_get_service_status('nginx'))
```

**Both work!** The MCP bridge provides:
- ✅ Structured output
- ✅ Consistent error handling
- ✅ Remote system support (via SSH)
- ✅ Same tools as Claude Desktop uses

## Example: Diagnostic Script

```python
#!/usr/bin/env python3
import sys
sys.path.insert(0, '/home/hashcat/.config/open-interpreter')
from mcp_bridge import *

print("=== System Health Check ===\n")

# System info
print("📊 System Information:")
print(sync_get_system_info())
print()

# Memory
print("💾 Memory Status:")
print(sync_get_memory_info())
print()

# Check critical services
for service in ['sshd', 'firewalld', 'chronyd']:
    print(f"🔧 Service: {service}")
    print(sync_get_service_status(service))
    print()

# Recent errors
print("⚠️  Recent Journal Errors:")
print(sync_get_journal_logs(lines=20))
```

## Native MCP Support Coming

Open Interpreter is working on native MCP client support. When that arrives, this bridge will become unnecessary, but for now it provides full MCP server access!

## References

- [Open Interpreter Computer API](https://docs.openinterpreter.com/code-execution/computer-api)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [Linux MCP Server](https://github.com/rhel-lightspeed/linux-mcp-server)

**Sources:**
- [Computer API Documentation](https://docs.openinterpreter.com/code-execution/computer-api)
- [OpenAI MCP Documentation](https://openai.github.io/openai-agents-python/mcp/)
