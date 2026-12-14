### cpu-compare
---
*Benchmorks CPU*

Suitable for comparing the speed of a single vCPU across different VPSes.

Measures:

The frequency a single vCPU runs at under load
How much faster or slower a one VPS is compared to another.
Works on 64-bit Linux on Intel and AMD. Requires Python 3.9 or newer. No compiler needed. On ARM64, the script will skip the additions but can still run SHA-256 and compression. Measuring frequency requires 'perf' and access to CPU performance counters.

The script pins one thread to one vCPU and runs five rounds measuring the throughput of sequential additions, SHA-256, and zlib compression. Speed is computed from the full wall time, including time waiting for CPU.

Measures only one vCPU out of all of them. Runs at low priority.
The script is functional but raw.

---

Extract at the same directory
```
tar -xzf cpu-compare-linux-x86_64.tar.gz --strip-components=1
```

Check and save result in .json
```
python3 -u cpu-compare.py --save <file name>.json
```

Compare two .joson files
```
python3 cpu-compare.py --compare <file_name>.json <file_name-2>.json
```
