# server-notes

A running log of servers and nodes I get my hands on. Hardware specs, benchmark results, things that work, things that don't, and whether the hardware is worth keeping around.

Each review lives in a **GitHub Issue** rather than a separate file. Open an issue using the machine name, add the relevant labels (`review`, `proxmox`, `linux`, `quirks`), and post the initial notes. I'll keep adding test results, fixes, and observations in the comments as I spend more time with the machine.

## What I test

**Hardware**
- Model, motherboard and revision, chassis
- CPU, RAM capacity and DIMM layout
- Storage, PCIe devices, NICs, and GPU
- OS or hypervisor, including kernel version

**Benchmarks**

I use the same basic set of tools across machines wherever possible. That makes it easier to compare hardware without relying on spec sheets alone.

- **CPU:** Clocks, temperatures, and sustained load (`lscpu`, `sensors`, `stress-ng`, `sysbench`)
- **Memory:** Capacity, channel configuration, and stability
- **Storage:** Read/write performance (`fio`, `dd`)
- **Networking:** Link speed and throughput (`ethtool`, `iperf3`)

**In practice**
- Noise and temperatures at idle and under load
- Power consumption, where measured
- BIOS oddities, missing headers, driver problems, and anything else that turns into a headache
- Final verdict: Is it worth running, and what is it actually good for?