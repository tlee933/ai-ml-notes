# Fastfetch Integration - F3d0raD3v Banner

**Date:** December 20, 2025
**Status:** ✅ Complete

---

## What's New

### Fastfetch Integration
- **Installed** fastfetch 2.48.1
- **Custom config** for F3d0raD3v theme
- **Two-column layout** optimized for 16:9 1440p displays

### New Layout

```
┌─────────────────────────────────────────────────────────────────┐
│            F3D0RAD3V - ROCm 7.11 Development Environment         │
└─────────────────────────────────────────────────────────────────┘

  Fedora Logo              │  ● MONITORING STATUS
  + System Info            │  ─────────────────────
                           │
  hashcat@fc43             │  📊 DASHBOARDS
  OS, Kernel, Packages     │  System, Network, GPU
  Shell, Terminal          │
  DE/WM, Theme, Icons      │  ⚙️  GPU MODES
  CPU, GPU, Memory, Disk   │  gpu-devmode, gpu-status
  ROCm, PyTorch, Uptime    │
  Color Palette            │  🤖 AI COMMANDS
                           │  ai-gpu, ai-temp, ai-rocm
                           │
                           │  🔐 ROCm Protection Active
```

---

## Features

### Left Column - Fastfetch
- **Fedora Logo** (small, blue/white)
- **System Info:**
  - User@hostname
  - OS & Kernel
  - Packages count
  - Shell & Terminal
  - DE/WM & Theme
  - CPU & GPU
  - Memory & Disk usage
  - **ROCm 7.11 Custom**
  - **PyTorch 2.11.0a0 (ROCm)**
  - Uptime
  - Color palette

### Right Column - Monitoring & Tools
- **Status:** Online/Offline indicator
- **Dashboards:** Grafana endpoints
- **GPU Modes:** Performance settings
- **Tools:** Quick commands
- **AI Commands:** Three categories
  - Quick commands (ai-gpu, ai-temp)
  - Monitoring (ai-stats, ai-power)
  - Dev tools (ai-code, ai-doc)
- **Footer:** ROCm protection status

---

## Files Created

**Fastfetch Config:**
- `~/.config/fastfetch/config-f3d0rad3v.jsonc` - Custom F3d0raD3v theme

**Banner Scripts:**
- `~/.config/monitoring_banner.sh` - New fastfetch-integrated version
- `~/.config/monitoring_banner.sh.pre-fastfetch` - Backup (previous version)
- `~/.config/monitoring_banner.sh.backup` - Original backup

---

## Customization

### Fastfetch Colors
All keys use **Fedora Blue** theme:
- `"keys": "blue"` - Fedora blue for all labels
- `"title": "blue"` - Username/hostname in blue
- `"user": "blue"` - User color
- `"host": "cyan"` - Host color

### Custom Modules
- **ROCm:** Shows custom build version
- **PyTorch:** Shows version with ROCm backend
- **Colors:** Terminal color palette display

---

## Usage

### Display Banner
```bash
banner
```

### Test Fastfetch Only
```bash
fastfetch --config ~/.config/fastfetch/config-f3d0rad3v.jsonc
```

### Edit Fastfetch Config
```bash
nano ~/.config/fastfetch/config-f3d0rad3v.jsonc
```

---

## Fastfetch Config Highlights

```jsonc
{
    "logo": {
        "type": "small",
        "source": "fedora",
        "color": {
            "1": "blue",    // Fedora blue
            "2": "white"    // White accent
        }
    },
    "display": {
        "separator": " ❯ ",     // Clean arrow separator
        "color": {
            "keys": "blue"       // All keys in Fedora blue
        }
    },
    "modules": [
        // Standard modules: os, kernel, packages, etc.
        {
            "type": "custom",
            "key": "ROCm",
            "format": "7.11 Custom (HIP 7.2.53220)"
        },
        {
            "type": "custom",
            "key": "PyTorch",
            "format": "2.11.0a0 (ROCm)"
        }
    ]
}
```

---

## Screen Real Estate Usage

**For 16:9 1440p (2560x1440):**
- **Banner width:** ~180 characters
- **Left column:** 90 chars (Fedora logo + system info)
- **Separator:** `│` (1 char)
- **Right column:** 80 chars (monitoring & commands)

**Optimized for:**
- Kitty terminal
- 1440p displays (2560x1440)
- 16:9 aspect ratio
- Clean, readable layout

---

## Benefits

✅ **Comprehensive Info** - System stats at a glance
✅ **Fedora Branding** - Logo + blue theme
✅ **Two-Column Layout** - Maximizes screen space
✅ **ROCm Focused** - Custom ROCm/PyTorch info
✅ **Professional Look** - Clean, aligned, elite
✅ **Quick Access** - All commands visible

---

## Performance

- **Load time:** ~0.2s (fastfetch + services check)
- **Cached:** Service status cached where possible
- **Lightweight:** Minimal overhead

---

## Rollback

### Restore pre-fastfetch version:
```bash
cp ~/.config/monitoring_banner.sh.pre-fastfetch ~/.config/monitoring_banner.sh
banner
```

### Restore original version:
```bash
cp ~/.config/monitoring_banner.sh.backup ~/.config/monitoring_banner.sh
banner
```

---

## Future Enhancements

Possible additions:
- [ ] Live GPU stats in fastfetch output
- [ ] Conditional colors (green/red) based on status
- [ ] More custom modules (Docker, K8s, etc.)
- [ ] Animation on first load
- [ ] GPU temperature display

---

**Status:** Fastfetch integrated! F3d0raD3v banner looking elite! 🚀

**Perfect for:** 16:9 1440p displays with Kitty terminal
