# Radeon VII Vulkan smoke test

## Result

**PASS — one bounded compute dispatch.** The test stages one signed 32-bit integer from host memory to device-local storage, dispatches one workgroup that adds one, copies the value back, waits for a fence, and verifies `42`.

## Environment

- OS: Windows 10 Pro, build 19045
- GPU: AMD Radeon VII, PCI vendor/device `1002:66AF`
- Python: 3.15.2, 64-bit
- Python Vulkan binding: `vulkan==1.3.275.1`
- Shader compiler: Khronos glslang 16.6.0
- Requested Vulkan API: 1.1; physical device reported API version 1.3.260

## Reproduction

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r smoke/requirements.txt
glslang -V --target-env vulkan1.1 -S comp -o smoke/add_one.spv smoke/add_one.comp
.\.venv\Scripts\python.exe smoke/vulkan_add_one.py
```

Observed output (driver version is printed as the Vulkan integer encoding):

```text
device=AMD Radeon VII vendor=0x1002 device=0x66af
apiVersion=4206852 driverVersion=8388887 queueFamily=0 queueFlags=0xf queueCount=1
input=41 result=42 expected=42 transfer_copy=host_to_device_and_device_to_host fence_signaled=true
PASS
```

This is a minimal functionality check, not a stability, performance, or thermal qualification. No extended load was run.

## Community-reported Radeon Pro VII result (Issue #8)

**Reported PASS — one bounded compute dispatch.** The contributor's output identifies the device as AMD Radeon Pro VII, vendor/device `1002:66A1`, and reports a synchronized host-to-device-to-host computation of `41 → 42`.

- Reported environment: Windows 11 Pro 26H2, build 26300.10075; AMD Ryzen 9 5900X; 32 GB RAM
- Vulkan-reported API version integer: `4206852`
- Vulkan-reported driver version integer: `8388887`
- Compute queue: family `0`, flags `0xf`, count `1`
- Result: `input=41 result=42 expected=42 transfer_copy=host_to_device_and_device_to_host fence_signaled=true`
- Source: [Issue #8](https://github.com/sergiojovani514-bot/VEGA-Revival/issues/8)

The issue attachment first shows a failed run of `vulkan_add_one0.py` whose filter required `1002:66AF`, then a passing run reporting `1002:66A1`. Its accompanying diff is inconsistent with that pass: read in the displayed direction, it changes an ID list containing `0x66A1` and `0x66AF` to only `0x66AF`. The project-side smoke test therefore accepts both IDs based on the reported passing output. This is community evidence, not an independently reproduced result. ID matching does not qualify every product that may share `0x66A1`, and no performance or stability claim is made.
