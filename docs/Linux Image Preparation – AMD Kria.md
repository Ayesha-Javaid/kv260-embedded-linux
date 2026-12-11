# Linux Image Preparation – AMD Kria KV260

## 1. Objective

Prepare a bootable Ubuntu Linux microSD card for the AMD Kria KV260 Vision AI Starter Kit.

The board uses its existing boot infrastructure to load the Linux image from the microSD card.

## 2. Hardware Requirements

- AMD Kria KV260 Vision AI Starter Kit.
- microSD card (16 GB or larger recommended).
- Windows development PC.
- microSD card reader.
- USB-to-UART connection for serial-console access.
- Ethernet cable for network connectivity.

## 3. Linux Image

The following Ubuntu image was used:

**Image filename:**

```text
iot-limerick-kria-classic-server-2404-classic-24.04-x07-20250423.img.xz
```

The image provides an Ubuntu 24.04-based Linux environment for the Kria platform.

## 4. Flashing the microSD Card

The compressed `.img.xz` image was written to the microSD card using a disk-imaging utility on Windows.

General procedure:

1. Connect the microSD card to the Windows PC.
2. Open the disk-imaging utility.
3. Select the downloaded Ubuntu image.
4. Select the correct microSD card as the destination.
5. Start the flashing operation.
6. Wait for the operation to complete.
7. Safely eject the microSD card.

**Important:** Verify the destination drive carefully before flashing. The operation overwrites the selected storage device.

## 5. Booting the KV260

1. Insert the prepared microSD card into the KV260.
2. Connect the UART interface to the development PC.
3. Open a serial terminal.
4. Configure the serial connection:

| Parameter | Value |
|---|---|
| COM port | COM4 |
| Baud rate | 115200 |
| Data bits | 8 |
| Parity | None |
| Stop bits | 1 |
| Flow control | None |

5. Power on the KV260.
6. Observe the boot messages through the serial terminal.
7. Wait for the Ubuntu login prompt.

The board successfully booted Ubuntu from the microSD card using its existing QSPI boot infrastructure. No QSPI firmware update was required for this boot procedure.

## 6. Initial Login

The initial login credentials supplied by the image were:

```text
Username: ubuntu
Password: ubuntu
```

At first login, the system requested a password change. The initial password was replaced with a new password.

**Security note:** Do not store actual passwords or other credentials in this repository.

## 7. Result

The KV260 successfully booted into Ubuntu Linux from the microSD card.

The serial console provided access to the Linux shell for subsequent system inspection, configuration, and development.

## 8. Next Steps

- Verify Linux kernel and system information.
- Inspect available hardware interfaces.
- Configure Ethernet connectivity.
- Establish remote development access through SSH.