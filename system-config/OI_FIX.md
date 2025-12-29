# Open Interpreter (oi) Fix

**Issue**: `oi` command was failing with `ImportError: undefined symbol: XML_SetAllocTrackerActivationThreshold`

**Root Cause**: Python 3.14 expat library compatibility issue (same as PyTorch build)

**Solution**: Added `LD_PRELOAD=/usr/lib64/libexpat.so.1` to the `oi` function in `.bashrc`

## Changes Made

Updated `~/.bashrc` line 577-594:

```bash
# Fixed oi function with ROCm environment and expat fix
oi() {
    (
        # Set ROCm environment
        export ROCM_PATH=/opt/rocm
        export HIP_PATH=/opt/rocm
        export PATH=/opt/rocm/bin:$PATH
        export LD_LIBRARY_PATH=/opt/rocm/lib:/opt/rocm/lib64:$LD_LIBRARY_PATH

        # Fix for Python 3.14 expat issue
        export LD_PRELOAD=/usr/lib64/libexpat.so.1

        # Activate venv and run interpreter
        source /home/hashcat/TheRock/.venv/bin/activate
        PYTHONWARNINGS="ignore" LITELLM_TELEMETRY=False LITELLM_LOG=ERROR \
            interpreter --profile /home/hashcat/.config/open-interpreter/profiles/llama-server.yaml "$@"
    )
}
```

Also updated related functions:
- `oi-llama()` - Added LD_PRELOAD
- `oi-ollama()` - Added LD_PRELOAD
- `oi-lms()` - Added LD_PRELOAD

## Testing

```bash
# Test version
oi --version
# Output: Open Interpreter 0.4.3 Developer Preview

# Reload bashrc to apply changes
source ~/.bashrc

# Now oi works in any new terminal
```

## Usage

All these now work:
- `oi` - Main Open Interpreter (uses llama-server)
- `oi-llama` - Explicitly use llama-server
- `oi-ollama` - Use Ollama backend
- `oi-lms` - Use LM Studio backend

**Status**: ✅ FIXED - Ready to use!

**Date**: December 17, 2025
