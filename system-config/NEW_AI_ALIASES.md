# New AI Aliases - Quick Reference

## Installation Complete! ✅

All new AI aliases have been added to:
- `~/.bashrc`
- `~/.zshrc`
- Banner display (visible on every new shell)

**To activate now:** `source ~/.bashrc` or `source ~/.zshrc`

## 🤖 AI Quick Commands

### System Monitoring
```bash
ai-gpu              # Show GPU temp, power, VRAM, clocks instantly
ai-temp             # Check all system temperatures
ai-stats            # Full system overview: CPU, RAM, disk
ai-top              # Show top 10 CPU-hungry processes
ai-power            # GPU power usage and efficiency
ai-vram             # VRAM usage breakdown
```

### Network & Connectivity
```bash
ai-net              # Test ping to github.com, google.com, anthropic.com
```

### ROCm & Performance
```bash
ai-rocm             # Comprehensive ROCm health check
ai-bench            # Analyze benchmark results in TheRock/
```

### File Operations
```bash
ai-find "pattern"   # Find files matching pattern
ai-clean            # Find large files (>1GB) in /tmp
ai-count            # Count lines of code in current directory
```

### Development Tools
```bash
ai-code "file.py"   # Analyze code for issues
ai-doc "function"   # Generate docstrings
ai-test "code"      # Create unit tests
ai-fix "error"      # Debug and fix errors
```

### Calculations & Utilities
```bash
ai-calc "15!"                           # Calculate factorial
ai-calc "convert 100F to celsius"       # Unit conversions
ai-calc "solve x^2 + 5x + 6 = 0"       # Math problems
```

### Calendar & Scheduling
```bash
ai-remind "meeting tomorrow at 3pm"    # Schedule reminder
ai-cal "appointment next Monday 9am"   # Create calendar event
```

### Help & Documentation
```bash
ai-help             # Show full capabilities guide
ai-examples         # View demo results and examples
```

### Advanced Monitoring
```bash
ai-watch            # Real-time GPU and CPU stats (refreshes every 2 seconds)
```

## Usage Examples

### Quick Stats
```bash
# Just type the command - no arguments needed
ai-gpu
ai-temp
ai-stats
```

### With Arguments
```bash
# Pass your request as a string
ai-calc "what is 2^64?"
ai-find "*.log files modified today"
ai-code "check mycode.py for bugs"
```

### Chaining
```bash
# Use regular shell features
ai-gpu && ai-temp     # Check GPU then all temps
watch -n 5 ai-gpu     # Monitor GPU every 5 seconds
```

## Full Command List

| Alias | Purpose | Example |
|-------|---------|---------|
| `ai-gpu` | GPU statistics | Just run it! |
| `ai-temp` | All temperatures | Just run it! |
| `ai-stats` | System overview | Just run it! |
| `ai-net` | Network test | Just run it! |
| `ai-top` | Top processes | Just run it! |
| `ai-power` | GPU power info | Just run it! |
| `ai-vram` | VRAM usage | Just run it! |
| `ai-rocm` | ROCm health | Just run it! |
| `ai-bench` | Analyze benchmarks | Just run it! |
| `ai-clean` | Find large files | Just run it! |
| `ai-watch` | Live monitoring | Ctrl+C to stop |
| `ai-calc` | Math/calculations | `ai-calc "100!"` |
| `ai-find` | File search | `ai-find "*.py"` |
| `ai-code` | Code analysis | `ai-code "script.py"` |
| `ai-doc` | Documentation | `ai-doc "def func():"` |
| `ai-test` | Unit testing | `ai-test "my code"` |
| `ai-fix` | Debug errors | `ai-fix "error msg"` |
| `ai-remind` | Reminders | `ai-remind "task"` |
| `ai-cal` | Calendar | `ai-cal "meeting"` |
| `ai-count` | Count code lines | Just run it! |
| `ai-help` | Show guide | Just run it! |
| `ai-examples` | View examples | Just run it! |

## Behind the Scenes

All aliases use `oi-batch` which:
- Runs Open Interpreter non-interactively
- Generates Python code to solve the task
- Executes the code
- Returns results
- Auto-exits (no hanging)

## Interactive Mode

For complex tasks, use interactive mode:
```bash
oi  # Full interactive session
```

Then describe your task naturally and iterate.

## What's Different from Regular `oi`?

| Feature | `oi` (interactive) | `ai-*` aliases |
|---------|-------------------|----------------|
| Usage | Multi-turn chat | One command |
| Speed | Slower (chat UI) | Fast (direct) |
| Feedback | Can iterate | Returns result |
| Best for | Complex projects | Quick tasks |
| Examples | "Help me build X" | "Show GPU temp" |

## Customization

### Add Your Own Aliases

Edit `~/.bashrc` or `~/.zshrc`:

```bash
# Add custom AI aliases
alias ai-myalias='oi-batch "your task here"'
```

### Modify Existing

```bash
# Make ai-gpu more detailed
alias ai-gpu='oi-batch "Show comprehensive GPU stats with graphs"'
```

## Tips & Tricks

### 1. Combine with Shell Tools
```bash
# Save output
ai-gpu > gpu_stats.txt

# Use in scripts
if ai-rocm | grep -q "healthy"; then
    echo "ROCm OK"
fi
```

### 2. Create Shortcuts
```bash
# Daily morning routine
alias morning='ai-stats && ai-gpu && ai-net'
```

### 3. Background Tasks
```bash
# Log stats periodically
while true; do ai-gpu >> daily_gpu.log; sleep 300; done &
```

### 4. Quick Debugging
```bash
# When something fails
ai-fix "$(cat error.log)"
```

## Troubleshooting

### Alias Not Found
```bash
# Reload shell config
source ~/.bashrc  # or ~/.zshrc

# Or restart terminal
```

### Slow Response
- First run initializes model (normal)
- Check llama-server: `systemctl status llama-server`
- Restart if needed: `sudo systemctl restart llama-server`

### Errors
```bash
# Check oi-batch is available
which oi-batch

# Test manually
oi-batch "hello world"

# Check logs
journalctl -u llama-server -n 50
```

## Performance

**Average response times:**
- Quick stats (`ai-gpu`): 3-5 seconds
- Calculations (`ai-calc`): 2-4 seconds
- File operations (`ai-find`): 5-10 seconds
- Complex tasks (`ai-code`): 10-30 seconds

**Tip:** Use interactive `oi` for tasks >30 seconds

## What's New in Your Shell

Your banner now shows:
- 🤖 **AI QUICK COMMANDS** - Fast operations
- 📊 **AI MONITORING** - System tracking
- 🔧 **AI DEVELOPMENT** - Code tools

Every time you open a terminal, you'll see available AI commands!

## Next Steps

1. **Try it now:**
   ```bash
   source ~/.bashrc  # Activate aliases
   ai-gpu            # Test GPU stats
   ai-help           # View full guide
   ```

2. **Explore:**
   ```bash
   ai-temp           # Check temperatures
   ai-stats          # System overview
   ai-net            # Network test
   ```

3. **Get creative:**
   ```bash
   ai-calc "fibonacci 20"
   ai-find "largest file in ~/Downloads"
   ai-code "optimize this loop: [your code]"
   ```

## Files Modified

- `~/.bashrc` - Added AI aliases section
- `~/.zshrc` - Added AI aliases section
- `~/.config/monitoring_banner.sh` - Added AI commands display
- `/home/hashcat/bin/oi-batch` - Created batch wrapper

## Documentation

- Full guide: `~/TheRock/open_interpreter_capabilities.md`
- Test results: `~/TheRock/OI_DEMO_RESULTS.md`
- This file: `~/TheRock/NEW_AI_ALIASES.md`

---

**Ready to use AI in your terminal? Just type any `ai-*` command!** 🚀
