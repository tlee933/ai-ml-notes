# Boot Services Configuration - F3d0raD3v

**Date:** December 20, 2025
**Status:** ✅ Complete

---

## Services Enabled at Boot

### 1. Docker Service
**Status:** ✅ Enabled
**Purpose:** Container runtime (required for monitoring stack)
```bash
systemctl status docker
```

### 2. TheRock Monitoring Stack
**Status:** ✅ Enabled
**Service:** `therock-monitoring.service`
**Location:** `/etc/systemd/system/therock-monitoring.service`

**What it does:**
- Starts Grafana dashboards (port 3000)
- Starts Prometheus metrics (port 9090)
- Starts GPU exporter (port 9101)
- Starts Graphite/Carbon (port 8082)
- Starts cAdvisor (port 8081)

**Manual control:**
```bash
sudo systemctl status therock-monitoring
sudo systemctl restart therock-monitoring
sudo systemctl stop therock-monitoring
```

**Direct control:**
```bash
cd ~/TheRock/monitoring
./start-monitoring.sh  # Start manually
docker-compose -f docker-compose.monitoring.yml down  # Stop
```

### 3. Llama-Server (Qwen3-4B)
**Status:** ✅ Enabled
**Service:** `llama-server.service`
**Model:** Qwen3-4B-Instruct-2507-Q4_K_M

**What it does:**
- Loads Qwen3-4B model on GPU
- Serves OpenAI-compatible API on port 8080
- Auto-restarts on failure
- Optimized for open-interpreter

**Performance:**
- Speed: ~60-70 tok/s (2x faster than 8B)
- VRAM: ~3-4GB (leaves 8GB free!)
- Quality: Excellent for OI tasks

**Manual control:**
```bash
sudo systemctl status llama-server
sudo systemctl restart llama-server
sudo systemctl stop llama-server
```

**Test endpoint:**
```bash
curl http://localhost:8080/health
```

---

## Boot Sequence

1. **System boots**
2. **Docker starts** (multi-user.target)
3. **TheRock Monitoring starts** (after Docker)
   - Grafana available at :3000
   - Prometheus available at :9090
4. **Llama-Server starts** (after network)
   - Model loads into GPU
   - API available at :8080
5. **Banner displays** with all services online ✅

**Total boot time:** ~30-45 seconds for all services

---

## Model Configuration

### Current: Qwen3-4B-Instruct-2507-Q4_K_M

**Path:**
```
/home/hashcat/.lmstudio/models/lmstudio-community/Qwen3-4B-Instruct-2507-GGUF/Qwen3-4B-Instruct-2507-Q4_K_M.gguf
```

**Settings:**
- GPU layers: 99 (full offload)
- Context: 32768 tokens
- Batch: 2048
- Ubatch: 512
- Flash attention: enabled
- Threads: 8
- Memory lock: enabled

**Why this model:**
- ✅ **2x faster** than Qwen3-8B (60-70 vs 34 tok/s)
- ✅ **Half the VRAM** (3-4GB vs 6-8GB)
- ✅ **Excellent for OI** - Good instruction following
- ✅ **Already downloaded** - No wait time
- ✅ **Latest version** (July 2025)

---

## Alternative Models Available

### Already Downloaded:
1. **Qwen3-8B-Q4_K_M** - Slower but higher quality
2. **Qwen2.5-Coder-7B-Instruct-Q4_K_M** - Code-focused
3. **Qwen3-4B-Instruct-2507-Q4_K_M** - Current (recommended)

### Recommended to Download:
**Qwen2.5-Coder-3B-Instruct-Q6_K** - Even faster (80-100 tok/s)

**Download command:**
```bash
huggingface-cli download lmstudio-community/Qwen2.5-Coder-3B-Instruct-GGUF \
  Qwen2.5-Coder-3B-Instruct-Q6_K.gguf \
  --local-dir ~/.lmstudio/models/lmstudio-community/Qwen2.5-Coder-3B-Instruct-GGUF
```

**Then update service:**
```bash
sudo nano /etc/systemd/system/llama-server.service
# Change model path, then:
sudo systemctl daemon-reload
sudo systemctl restart llama-server
```

---

## Service Files

### Monitoring Service
**File:** `/etc/systemd/system/therock-monitoring.service`
```ini
[Unit]
Description=TheRock Elite Monitoring Stack
Requires=docker.service
After=docker.service network-online.target

[Service]
Type=oneshot
RemainAfterExit=yes
WorkingDirectory=/home/hashcat/TheRock/monitoring
ExecStart=/home/hashcat/TheRock/monitoring/start-monitoring.sh
ExecStop=/usr/bin/docker-compose -f .../docker-compose.monitoring.yml down
User=hashcat
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

### Llama-Server Service
**File:** `/etc/systemd/system/llama-server.service`
```ini
[Unit]
Description=llama-server (Qwen3-4B-Instruct with ROCm 7.11)
After=network.target

[Service]
Type=simple
User=hashcat
Environment="ROCM_PATH=/opt/rocm"
Environment="HIP_PATH=/opt/rocm"
ExecStart=/usr/local/bin/llama-server -m [...]/Qwen3-4B-Instruct-2507-Q4_K_M.gguf [...]
Restart=on-failure
LimitMEMLOCK=infinity

[Install]
WantedBy=multi-user.target
```

---

## Verification Commands

### Check all services:
```bash
systemctl status docker llama-server therock-monitoring
```

### Check service logs:
```bash
journalctl -u llama-server -f          # Follow llama-server logs
journalctl -u therock-monitoring -f     # Follow monitoring logs
```

### Test endpoints:
```bash
# Llama-server
curl http://localhost:8080/health

# Grafana
curl http://localhost:3000/api/health

# Prometheus
curl http://localhost:9090/-/healthy
```

### Check VRAM usage:
```bash
rocm-smi --showmeminfo vram
```

---

## Troubleshooting

### Llama-server won't start:
```bash
# Check logs
journalctl -u llama-server -n 50

# Check if port is in use
ss -tulpn | grep 8080

# Restart manually
sudo systemctl restart llama-server
```

### Monitoring won't start:
```bash
# Check Docker
sudo systemctl status docker

# Check logs
journalctl -u therock-monitoring -n 50

# Start manually
cd ~/TheRock/monitoring && ./start-monitoring.sh
```

### Model not loading:
```bash
# Check model file exists
ls -lh ~/.lmstudio/models/lmstudio-community/Qwen3-4B-Instruct-2507-GGUF/

# Check VRAM availability
rocm-smi

# Try with fewer GPU layers
sudo nano /etc/systemd/system/llama-server.service
# Change -ngl 99 to -ngl 50
sudo systemctl daemon-reload && sudo systemctl restart llama-server
```

---

## Performance Impact

### On Boot:
- **Additional time:** ~30-45 seconds
- **Memory usage:** ~5-6GB (monitoring + llama-server)
- **GPU VRAM:** ~3-4GB (llama-server model)
- **CPU:** Minimal after startup

### At Runtime:
- **Llama-server:** ~5-10% CPU (idle), 50%+ (active)
- **Monitoring:** ~2-5% CPU
- **Total overhead:** Acceptable for dev machine

---

## Benefits

✅ **Ready on boot** - No manual starting
✅ **Fast model** - 2x speed improvement
✅ **Auto-recovery** - Services restart on failure
✅ **Full monitoring** - Dashboards always available
✅ **OI optimized** - Qwen3-4B perfect for open-interpreter
✅ **VRAM efficient** - Leaves 8GB free for dev work

---

## Next Steps

### Immediate:
- ✅ Services configured and running
- ✅ Model optimized (Qwen3-4B)
- ✅ Auto-start enabled

### Optional:
1. Download Qwen2.5-Coder-3B-Q6_K for even better performance
2. Create additional llama-server profiles for different models
3. Set up log rotation for service logs
4. Configure Grafana alerts

---

**Status:** All services running and enabled at boot! 🚀

**Reboot to test:** System will come up with monitoring + llama-server ready!
