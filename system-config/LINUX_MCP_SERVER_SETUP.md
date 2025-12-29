# Linux MCP Server - Installation Complete

**Version:** 0.1.0a4
**Installation Date:** 2025-12-27
**Location:** `~/.local/bin/linux-mcp-server`

## What is it?

The Linux MCP Server allows AI assistants (like Claude) to directly query your Fedora system's status, logs, and diagnostics through the Model Context Protocol (MCP). Instead of manually running commands and copying output, the AI can autonomously gather system information.

## Installation Summary

✓ **Installed via pip** to `~/.local/bin/linux-mcp-server`
✓ **Configuration created** at `~/.config/linux-mcp-server/env.sh`
✓ **Claude Desktop config** created at `~/.config/Claude/claude_desktop_config.json`
✓ **Logs directory** at `~/.local/share/linux-mcp-server/logs/`

## Available Tools

The MCP server provides these capabilities:

### System Information
- `get_system_information` - OS version, kernel, hostname, uptime
- `get_cpu_information` - Processor details and system load
- `get_memory_information` - RAM and swap usage
- `get_disk_usage` - Filesystem usage and mount points
- `get_hardware_information` - CPU arch, PCI/USB devices, memory hardware

### Service Management
- `list_services` - All systemd services with status
- `get_service_status` - Detailed info for specific services
- `get_service_logs` - Recent entries for a service

### Process Management
- `list_processes` - Running processes with CPU/memory usage
- `get_process_info` - Detailed process information

### Logs & Audit
- `get_journal_logs` - Query systemd journal with filters
- `get_audit_logs` - Read audit logs
- `read_log_file` - Access whitelisted log files

### Network Diagnostics
- `get_network_interfaces` - Interface config and stats
- `get_network_connections` - Active connections
- `get_listening_ports` - Listening ports

### Storage
- `list_block_devices` - Block devices and partitions
- `list_directories` - Directory contents with sorting

## Configuration

### Environment Variables
The server is configured with these settings in `~/.config/linux-mcp-server/env.sh`:

```bash
LINUX_MCP_ALLOWED_LOG_PATHS="/var/log/messages,/var/log/journal,/home/hashcat/TheRock,/var/log"
LINUX_MCP_LOG_LEVEL="INFO"
LINUX_MCP_SSH_KEY_PATH="$HOME/.ssh/id_ed25519"
LINUX_MCP_USER="hashcat"
```

### Claude Desktop Integration
The server is configured in `~/.config/Claude/claude_desktop_config.json` to automatically connect when you use Claude Desktop.

## Manual Usage

To run the server manually:

```bash
# Load environment configuration
source ~/.config/linux-mcp-server/env.sh

# Start the server
~/.local/bin/linux-mcp-server
```

The server will run and listen for MCP client connections. Press Ctrl+C to stop.

## Remote System Access

The server supports SSH-based access to remote systems. It uses your SSH key at `~/.ssh/id_ed25519` for authentication.

To query a remote system, the AI can specify the hostname in tool calls (assuming SSH access is configured).

## Security Notes

- **Read-only access**: The MCP server provides READ-ONLY system information
- **Log whitelist**: Only logs in `LINUX_MCP_ALLOWED_LOG_PATHS` are accessible
- **SSH key auth**: Remote access requires SSH key authentication (no passwords)
- **No destructive operations**: The server cannot modify system state

## Logs

Server logs are stored at:
- Text logs: `~/.local/share/linux-mcp-server/logs/server.log`
- JSON logs: `~/.local/share/linux-mcp-server/logs/server.json`

## Known Issues

### Starlette Dependency Conflict
Installing linux-mcp-server upgraded starlette to 0.50.0, which conflicts with:
- fastapi (requires <0.38.0)
- open-interpreter (requires <0.38.0)

**Status:** ✓ Tested - open-interpreter still works despite the warning

If issues arise, you can reinstall open-interpreter's dependencies:
```bash
pip install --force-reinstall 'starlette<0.38.0'
```

## References

- [GitHub Repository](https://github.com/rhel-lightspeed/linux-mcp-server)
- [Fedora Magazine Article](https://fedoramagazine.org/find-out-how-your-fedora-system-really-feels-with-the-linux-mcp-server/)
- [Model Context Protocol](https://modelcontextprotocol.io/)

## Next Steps

To use the Linux MCP Server:

1. **With Claude Desktop**: Restart Claude Desktop - the server will auto-connect
2. **With other MCP clients**: Configure them to run `~/.local/bin/linux-mcp-server`
3. **Test it**: Ask the AI to check system status, service health, or analyze logs

The AI can now autonomously gather system information to help troubleshoot issues!
