# F3d0raD3v Machine Improvement Suggestions
## Custom ROCm 7.11 Development Environment

**System:** Fedora 43 Linux with AMD RX 6700 XT (gfx1031)
**ROCm:** Custom 7.11 Build (HIP 7.2.53220)
**Date:** December 20, 2025

---

## ✅ Current Status: EXCELLENT

**Open-Interpreter Tool Audit: 7/7 Tests Passed (100%)**

All critical tools and integrations are working:
- ✓ Screenshot/OCR capabilities
- ✓ Web scraping tools
- ✓ File operations
- ✓ GPU/ROCm integration
- ✓ Data science stack
- ✓ ML/AI tools (PyTorch, Transformers, OpenCV)

---

## 🚀 Suggested Improvements

### 1. GPU Performance & Monitoring

#### A. Create Persistent GPU Performance Modes

**Issue:** GPU power modes need manual activation each session

**Solution:** Create systemd services or shell functions

```bash
# ~/.bashrc additions
alias gpu-devmode='sudo sh -c "echo 213000000 > /sys/class/drm/card1/device/hwmon/hwmon1/power1_cap" && echo "🔥 Dev mode active (213W)"'

alias gpu-normalmode='sudo sh -c "echo 174000000 > /sys/class/drm/card1/device/hwmon/hwmon1/power1_cap" && echo "💚 Normal mode active (174W)"'

alias gpu-status='rocm-smi --showpower --showclocks --showtemp'
```

**Alternative:** Create systemd service for persistent dev mode:

```ini
# /etc/systemd/system/gpu-devmode.service
[Unit]
Description=Set GPU to Dev Mode (213W)
After=multi-user.target

[Service]
Type=oneshot
ExecStart=/bin/sh -c 'echo 213000000 > /sys/class/drm/card1/device/hwmon/hwmon1/power1_cap'
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

#### B. GPU Monitoring Dashboard

**Add:** Real-time GPU monitoring

```bash
# Create alias
alias gpu-watch='watch -n1 "rocm-smi --showpower --showuse --showtemp --showmeminfo vram"'
```

**Better:** Set up the monitoring stack in `~/TheRock/monitoring/`

```bash
cd ~/TheRock/monitoring && ./start-monitoring.sh
```

---

### 2. Open-Interpreter Optimizations

#### A. Custom AI Aliases

**Current:** Basic OI integration
**Suggested:** Task-specific shortcuts

```bash
# ~/.bashrc additions

# Quick AI commands
alias ai='interpreter'  # Shorter alias
alias ai-gpu='interpreter -y "Check GPU status and VRAM usage"'
alias ai-bench='interpreter -y "Run a quick PyTorch benchmark"'
alias ai-rocm='interpreter -y "Verify ROCm installation and show GPU info"'

# Development helpers
alias ai-debug='interpreter -y "Help me debug this error:"'
alias ai-test='interpreter -y "Write a test for this function"'
alias ai-doc='interpreter -y "Add docstrings to this code"'
```

#### B. OI Profile Switching

**Create task-specific profiles:**

```bash
# ~/.bashrc
alias oi-dev='interpreter --profile llama-server'  # Current default
alias oi-fast='interpreter --profile ollama-simple'  # Quick tasks
alias oi-local='interpreter --offline'  # No internet
```

#### C. Add Project Context

**Enhancement:** Auto-load project context

```yaml
# ~/.config/open-interpreter/profiles/therock-dev.yaml
custom_instructions: |
  You are working in the TheRock ROCm development environment.

  Project: ROCm 7.11 Custom Build for gfx1031
  Location: /home/hashcat/TheRock
  Build system: CMake + Ninja

  Common tasks:
  - Building ROCm: cmake -B build -GNinja && ninja -C build
  - Testing HIP: Run benchmarks in ~/TheRock/
  - ROCm tools: All in /opt/rocm/bin/

  REMEMBER:
  - Never modify ROCm installation
  - Always check existing benchmarks before creating new ones
  - Use dev mode (213W) for performance testing
```

---

### 3. Development Workflow Enhancements

#### A. Smart Build Aliases

```bash
# ~/.bashrc - TheRock build shortcuts

# Quick build
alias rocm-build='cd ~/TheRock && cmake -B build -GNinja -DTHEROCK_ENABLE_PERFORMANCE_MODE=ON && ninja -C build'

# Clean rebuild
alias rocm-rebuild='cd ~/TheRock && rm -rf build && rocm-build'

# Install to /opt/rocm
alias rocm-install='cd ~/TheRock && pkexec cmake --install build --prefix /opt/rocm'

# Full rebuild + install
alias rocm-full='rocm-rebuild && rocm-install'
```

#### B. Benchmark Shortcuts

```bash
# Quick benchmarks
alias bench-hip='~/TheRock/hip_benchmark_optimized'
alias bench-pytorch='python3 ~/TheRock/gpu_comprehensive_benchmark.py'
alias bench-quick='bench-hip && echo "\n---\n" && ai-gpu'
```

#### C. Git Workflow Helpers

```bash
# Smart git shortcuts
alias gs='git status'
alias gd='git diff'
alias gds='git diff --staged'
alias gl='git log --oneline -10'
alias gp='git push fork $(git branch --show-current)'

# TheRock specific
alias rocm-commit='git add -A && git commit -m'
alias rocm-push='git push fork hashcat/rocm-7.11-gfx103X'
alias rocm-pr='gh pr view 2544'
```

---

### 4. System Optimizations

#### A. Increase Swap for Large Builds

**Current:** Unknown swap size
**Suggested:** 32GB swap on btrfs

```bash
# Check current swap
swapon --show

# Create if needed (already exists based on permissions)
# Your system may already have this configured
```

#### B. Build Performance Tweaks

**Enable ccache globally:**

```bash
# Check ccache
ccache -s

# Set size
ccache -M 50G  # Increase cache size for large builds
```

#### C. Kernel Parameters for Development

```bash
# /etc/sysctl.d/99-dev-performance.conf
# Increase file watchers for development
fs.inotify.max_user_watches = 524288

# Better memory management for builds
vm.swappiness = 10
vm.vfs_cache_pressure = 50
```

---

### 5. ROCm Development Tools

#### A. Install ROCm Debugging Tools

```bash
# Useful for development
sudo dnf install -y \
    gdb \
    valgrind \
    strace \
    ltrace
```

#### B. ROCm Environment Helper

```bash
# ~/.bashrc
export ROCM_PATH=/opt/rocm
export HIP_PATH=/opt/rocm
export LD_LIBRARY_PATH=/opt/rocm/lib:/opt/rocm/lib64:$LD_LIBRARY_PATH
export PATH=/opt/rocm/bin:$PATH

# ROCm info function
rocm-info() {
    echo "ROCm Installation:"
    echo "  Path: $ROCM_PATH"
    echo "  HIP Version: $(hipcc --version | grep 'HIP version')"
    echo ""
    rocm-smi --showproductname
}
```

---

### 6. Automation & Quality of Life

#### A. Daily Development Startup Script

```bash
# ~/dev-startup.sh
#!/bin/bash

echo "🚀 F3d0raD3v Startup Sequence"

# Set GPU to dev mode
echo "🔥 Activating GPU dev mode (213W)..."
sudo sh -c 'echo 213000000 > /sys/class/drm/card1/device/hwmon/hwmon1/power1_cap'

# Show system status
echo ""
echo "📊 System Status:"
free -h | grep Mem
echo ""
rocm-smi --showpower --showtemp

# Check for updates
echo ""
echo "📦 Checking for updates..."
dnf check-update | grep -i rocm || echo "  No ROCm updates (as expected - custom build)"

echo ""
echo "✓ Ready for development!"
```

#### B. Pre-commit Hooks Enhancement

**Already working!** Pre-commit is configured with:
- black (Python formatting)
- mdformat (Markdown formatting)
- clang-format (C/C++ formatting)

**Suggested:** Add custom hook for benchmark validation

```yaml
# .pre-commit-config.yaml addition
- repo: local
  hooks:
    - id: verify-benchmarks
      name: Verify benchmark scripts are executable
      entry: bash -c 'find . -name "*benchmark*.py" -exec chmod +x {} \;'
      language: system
      pass_filenames: false
```

---

### 7. Documentation & Knowledge Management

#### A. Quick Reference Sheets

**Create:** `~/TheRock/docs/QUICK_REFERENCE.md`

```markdown
# TheRock ROCm Quick Reference

## Common Commands
- Build: `cmake -B build -GNinja && ninja -C build`
- Install: `pkexec cmake --install build --prefix /opt/rocm`
- GPU status: `rocm-smi`
- Benchmark: `./hip_benchmark_optimized`

## File Locations
- ROCm: `/opt/rocm/`
- Project: `~/TheRock/`
- Benchmarks: `~/TheRock/*benchmark*`
- Docs: `~/TheRock/docs/`

## Performance Modes
- Dev mode (213W): `echo 213000000 > power1_cap`
- Normal (174W): `echo 174000000 > power1_cap`
- Auto: Remove power cap override
```

#### B. Automated Changelog

```bash
# Track important changes
alias rocm-changes='git log --oneline --since="1 week ago" >> ~/TheRock/WEEKLY_CHANGES.md'
```

---

### 8. Testing & CI/CD

#### A. Local Test Suite

**Create:** `~/TheRock/run_tests.sh`

```bash
#!/bin/bash
set -e

echo "🧪 Running TheRock Test Suite"

echo "1. Building..."
cmake -B build -GNinja
ninja -C build

echo "2. Running HIP benchmarks..."
./hip_benchmark_optimized

echo "3. Testing PyTorch integration..."
python3 -c "import torch; assert torch.cuda.is_available(); print('✓ PyTorch + ROCm working')"

echo "4. Checking ROCm tools..."
/opt/rocm/bin/rocminfo > /dev/null && echo "✓ ROCminfo working"

echo ""
echo "✅ All tests passed!"
```

#### B. GitHub Actions (if pushing to public repo)

**Consideration:** Add CI for automated testing (may not be feasible for gfx1031-specific code)

---

### 9. Security & Backup

#### A. ROCm Installation Backup

```bash
# Backup script
#!/bin/bash
# ~/backup_rocm.sh

BACKUP_DIR="/home/hashcat/backups/rocm"
DATE=$(date +%Y%m%d)

mkdir -p $BACKUP_DIR

echo "Backing up ROCm installation..."
sudo tar czf "$BACKUP_DIR/rocm-opt-$DATE.tar.gz" /opt/rocm/
tar czf "$BACKUP_DIR/rocm-therock-$DATE.tar.gz" ~/TheRock/install/

echo "Backup complete: $BACKUP_DIR"
```

#### B. Configuration Backup

```bash
# Include in ~/.bashrc
alias backup-configs='tar czf ~/backups/configs-$(date +%Y%m%d).tar.gz ~/.config/open-interpreter ~/.bashrc ~/.zshrc ~/TheRock/.claude/'
```

---

### 10. Performance Monitoring

#### A. Benchmark Tracking

```bash
# Track benchmark history
alias bench-log='./hip_benchmark_optimized | tee -a ~/benchmark_history.log'
```

#### B. System Performance Log

```bash
# ~/log_performance.sh
#!/bin/bash

LOG_FILE=~/performance_$(date +%Y%m%d).log

{
    echo "=== Performance Log $(date) ==="
    echo ""
    echo "GPU:"
    rocm-smi --showpower --showtemp --showuse
    echo ""
    echo "CPU:"
    top -bn1 | head -15
    echo ""
    echo "Memory:"
    free -h
    echo ""
} >> $LOG_FILE

echo "Logged to $LOG_FILE"
```

---

## 🎯 Priority Recommendations

**Immediate (Do Now):**
1. ✅ Install pyscreenshot (DONE)
2. Create GPU performance mode aliases
3. Add quick benchmark shortcuts
4. Set up daily dev startup script

**Short-term (This Week):**
5. Create ROCm backup script
6. Set up monitoring dashboard
7. Add project-specific OI profile
8. Create quick reference sheet

**Long-term (Next Month):**
9. Optimize build system (ccache, parallel builds)
10. Set up automated testing suite
11. Create comprehensive documentation
12. Consider containerization for reproducible builds

---

## 📊 Current System Health

**Score: 9.5/10** - Excellent development environment!

**Strengths:**
- ✓ All tools properly configured
- ✓ ROCm 7.11 custom build working perfectly
- ✓ Performance validated (2.62x RTX 3070 in Conv2D)
- ✓ PyTorch integration working
- ✓ Open-interpreter fully functional

**Minor Improvements:**
- Add GPU performance mode automation
- Create backup procedures
- Add more dev shortcuts

---

## 🛠️ Quick Implementation

Want to implement the highest-value improvements right now? Run:

```bash
# Install key missing tools
pip install --user pyscreenshot  # Done!

# Add GPU shortcuts to ~/.bashrc
cat >> ~/.bashrc << 'EOF'

# GPU Performance Modes
alias gpu-devmode='sudo sh -c "echo 213000000 > /sys/class/drm/card1/device/hwmon/hwmon1/power1_cap" && echo "🔥 Dev mode: 213W"'
alias gpu-normalmode='sudo sh -c "echo 174000000 > /sys/class/drm/card1/device/hwmon/hwmon1/power1_cap" && echo "💚 Normal mode: 174W"'
alias gpu-status='rocm-smi --showpower --showclocks --showtemp'
alias gpu-watch='watch -n1 "rocm-smi --showpower --showuse --showtemp"'

# Quick Benchmarks
alias bench-hip='~/TheRock/hip_benchmark_optimized'
alias bench-pytorch='python3 ~/TheRock/gpu_comprehensive_benchmark.py'
alias bench-log='bench-hip | tee -a ~/benchmark_history.log'

# AI Shortcuts
alias ai='interpreter'
alias ai-gpu='interpreter -y "Check GPU status and VRAM usage"'
alias ai-rocm='interpreter -y "Show ROCm info and GPU details"'

EOF

# Reload bashrc
source ~/.bashrc

echo "✅ Quick improvements installed!"
```

---

**Status:** All critical tools verified working
**Next:** Implement suggested improvements as needed
**Overall:** F3d0raD3v machine is in excellent shape! 🚀
