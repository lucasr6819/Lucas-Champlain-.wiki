# Linux Input/Output - Lab

## Objective

The objective of this lab was to explore and understand the Input/Output properties of different devices in Linux and gain familiarity with the Linux operating system. If access to the Linux virtual machine was unavailable, the documentation from Week-1.2 provided instructions to recreate it.

## Summary

### Linux I/O Performance Monitoring
- Installed and used `htop` and `iotop` for system monitoring.
- Explored IO monitoring features to troubleshoot system performance, determining user impact on IO performance.

### General I/O Statistics
- Installed `iostat` via `sysstat` package.
- Explored various CPU and device utilization reports provided by `iostat`, aiding administrators in understanding system idle time and disk I/O requests.

### Measuring I/O latency in Disks
- Utilized `ioping` to monitor disk latency in real-time, similar to how `ping` shows network latency.
- Installed and ran `ioping` to measure hard drive I/O performance from the current directory.

### Testing RAM I/O
- Installed and employed `sysbench` to test memory and determine latency, acknowledging that RAM also influences I/O performance.

## Reflection

This lab provided hands-on experience in using Linux system administration tools to delve into various aspects of Input/Output performance. The tools explored offered insights into disk and memory I/O, CPU utilization, and device statistics. Understanding how to monitor and interpret these metrics equips administrators to troubleshoot system performance effectively.

By navigating through different commands like `iotop`, `iostat`, `ioping`, and `sysbench`, I gained practical exposure to diagnosing and evaluating system performance in Linux. The lab highlighted the significance of both disk and RAM I/O and how they collectively impact overall system efficiency.

Overall, this lab was instrumental in reinforcing the practical aspects of Linux system monitoring and understanding the nuances of system performance through diverse I/O monitoring tools.