# Linux Boot and Initial Setup – AMD Kria KV260

## 1. Objective

Verify the successful boot of Ubuntu Linux on the AMD Kria KV260 and inspect the board's hardware and operating-system configuration.

All initial checks were performed through the UART serial console.

## 2. Operating System Verification

Command:

```bash
cat /etc/os-release
```

Result:

- Operating system: Ubuntu 24.04.2 LTS
- Release codename: Noble

## 3. Kernel and Architecture Verification

Command:

```bash
uname -a
```

Observed kernel:

```text
Linux kria 6.8.0-1015-xilinx
```

The board runs a 64-bit ARM Linux kernel.

Additional command:

```bash
uname -m
```

Expected architecture:

```text
aarch64
```

## 4. Board Identification

Command:

```bash
cat /proc/device-tree/model
```

Observed board model:

```text
ZynqMP KV260 revB
```

This confirms that Linux has identified the target platform as the AMD Kria KV260.

## 5. Processor Information

Command:

```bash
lscpu
```

Observed processor characteristics:

- Architecture: AArch64
- Processor: ARM Cortex-A53
- CPU cores: 4
- Operating mode: 64-bit

## 6. Memory Inspection

Command:

```bash
free -h
```

Observed total memory:

```text
3.8 GiB
```

The available memory was approximately 3.4 GiB during the initial inspection.

## 7. Storage Inspection

Command:

```bash
lsblk
```

The microSD card appeared as:

```text
mmcblk1
```

The partition layout included:

| Partition | Approximate size | Mount point |
|---|---:|---|
| mmcblk1p1 | 1 GB | /boot/firmware |
| mmcblk1p2 | 13.8 GB | / |

The root filesystem was successfully mounted from the microSD card.

## 8. Serial Console Configuration

The board was accessed using the USB-to-UART interface.

Windows identified the serial connection as COM4, corresponding to USB Serial Converter B.

PuTTY was configured with:

- Serial line: COM4
- Speed: 115200
- Data bits: 8
- Stop bits: 1
- Parity: None
- Flow control: None

The serial console provided an interactive Linux shell.

## 9. Fan Control and Hardware Monitoring

The Linux hardware-monitoring subsystem was inspected.

Command:

```bash
ls /sys/class/hwmon/
```

The following hardware-monitoring devices were identified:

| Device | Function |
|---|---|
| hwmon0 | AMS temperature monitoring |
| hwmon1 | PWM fan controller |
| hwmon2 | INA260 power monitoring |

The fan-control service was checked using:

```bash
systemctl status fancontrol
```

The service was active and enabled.

Fan PWM configuration was inspected using:

```bash
cat /sys/class/hwmon/hwmon1/pwm1
```

Observed value:

```text
15
```

PWM control status:

```bash
cat /sys/class/hwmon/hwmon1/pwm1_enable
```

Observed value:

```text
1
```

The temperature sensor was inspected using:

```bash
cat /sys/class/hwmon/hwmon0/temp1_input
```

Initial readings were approximately 31.6–32.8 °C.

The existing automatic fan-control configuration was left unchanged.

**Note:** The PWM value represents the configured control value, not a measured fan RPM. No fan tachometer input was exposed through the inspected hwmon interface.

## 10. Ethernet Interface Inspection

The primary Ethernet interface was identified as:

```text
eth0
```

Interface status was inspected using:

```bash
ip -br addr
```

The interface was initially down. It was brought up using:

```bash
sudo ip link set eth0 up
```

Physical link detection was checked using:

```bash
cat /sys/class/net/eth0/carrier
```

A value of `1` indicated that a physical Ethernet link was detected.

NetworkManager was found to be active:

```bash
systemctl is-active NetworkManager
```

The existing wired connection profile was configured for automatic IPv4 configuration:

```text
ipv4.method: auto
```

The initial Ethernet connection attempt failed to obtain an IP configuration. A different router Ethernet port was subsequently used, after which NetworkManager reported the connection as connected.

**Pending verification:** Confirm the assigned IPv4 address, default gateway, and network connectivity.

## 11. Current System Status

At this stage:

- Ubuntu boots successfully from microSD.
- The KV260 is accessible through the UART serial console.
- The Linux environment and hardware-monitoring interfaces have been inspected.
- The Ethernet physical connection has been established using a different router port.
- Remote SSH access has not yet been configured.

## 12. Next Steps

1. Verify Ethernet IP configuration.
2. Configure and test SSH access.
3. Inspect the FPGA manager interface.
4. Examine the Linux device tree.
5. Begin Linux-based PL-to-PS hardware integration.