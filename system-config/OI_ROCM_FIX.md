# Open Interpreter ROCm Environment Fix

## Problem
Open Interpreter (OI) was not able to access ROCm environment variables when running Python code, causing PyTorch to fail to detect the GPU.

## Root Cause
OI uses Jupyter kernels to execute Python code. The Jupyter kernel configuration at `~/.local/share/jupyter/kernels/python3/kernel.json` had an empty `env` field, so it wasn't inheriting ROCm environment variables from the shell.

## Solution
Updated the Jupyter kernel configuration to include ROCm environment variables:

**File:** `~/.local/share/jupyter/kernels/python3/kernel.json`

```json
{
 "argv": [
  "/usr/bin/python3",
  "-m",
  "ipykernel_launcher",
  "-f",
  "{connection_file}"
 ],
 "display_name": "Python 3 (ipykernel)",
 "language": "python",
 "metadata": {
  "debugger": true
 },
 "env": {
  "ROCM_PATH": "/opt/rocm",
  "HIP_PATH": "/opt/rocm",
  "HIP_PLATFORM": "amd",
  "HIP_COMPILER": "clang",
  "HIP_DEVICE_LIB_PATH": "/opt/rocm/lib/llvm/amdgcn/bitcode",
  "LD_LIBRARY_PATH": "/opt/rocm/lib:/opt/rocm/lib64:/opt/rocm/lib/llvm/lib:${LD_LIBRARY_PATH}",
  "PATH": "/opt/rocm/bin:/opt/rocm/lib/llvm/bin:${PATH}"
 }
}
```

## Verification

### Quick Jupyter Kernel Test
```bash
python3 << 'EOF'
import time
from jupyter_client import KernelManager

km = KernelManager(kernel_name="python3")
km.start_kernel()
kc = km.client()
kc.start_channels()

while not kc.is_alive():
    time.sleep(0.1)
time.sleep(1)

code = """
import os, torch
print("ROCM_PATH:", os.environ.get('ROCM_PATH'))
print("CUDA available:", torch.cuda.is_available())
if torch.cuda.is_available():
    print("GPU:", torch.cuda.get_device_name(0))
"""

kc.execute(code)
time.sleep(2)

while True:
    try:
        msg = kc.get_iopub_msg(timeout=3)
        if msg['msg_type'] == 'stream':
            print(msg['content']['text'], end='')
        elif msg['msg_type'] == 'status' and msg['content']['execution_state'] == 'idle':
            break
    except:
        break

kc.stop_channels()
km.shutdown_kernel()
EOF
```

Expected output:
```
ROCM_PATH: /opt/rocm
CUDA available: True
GPU: AMD Radeon RX 6700 XT
```

### Test with Open Interpreter
```bash
# Interactive test
interpreter --profile llama-server

# Then in OI, run:
# import torch; print(torch.cuda.is_available())
```

## Damage Assessment

**No damage found!** OI only installed a few harmless packages:

### Recently Installed (Dec 20, 2024)
- `pyscreenshot-3.1` - Screenshot library
- `mss-10.1.0` - Screenshot backend
- `EasyProcess-1.1` - Process management helper
- `jeepney-0.9.0` - D-Bus library for Linux
- `setuptools-80.9.0` - Updated setuptools (triggers deprecation warning)

### ROCm System Status
- ✓ ROCm files in `/opt/rocm` intact
- ✓ `/etc/ld.so.conf.d/rocm.conf` unchanged
- ✓ PyTorch 2.11.0a0+gite8905fc working
- ✓ CUDA/ROCm detection working
- ✓ GPU: AMD Radeon RX 6700 XT detected

## Auto-Update Behavior
OI has code to **prompt** for updates but does **not** auto-update. It displays:
```
> **A new version of Open Interpreter is available.**
> Please run: `pip install --upgrade open-interpreter`
```

The user must manually run the upgrade command. OI won't upgrade itself.

## Notes
- OI version: 0.4.3
- Backup of original kernel.json saved to `kernel.json.backup`
- The setuptools deprecation warning about `pkg_resources` is harmless (will be fixed in setuptools 81+)

## See Also
- OI configuration: `~/.config/open-interpreter/profiles/llama-server.yaml`
- OI system Python: `/usr/bin/python3` (Python 3.14.2)
- PyTorch location: `~/.local/lib/python3.14/site-packages/torch/`
