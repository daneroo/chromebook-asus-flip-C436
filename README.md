# Chromebook Asus Flip C436

On 2025-12-01 I installed custom coreboot firmware (and utilities) for my Asus Flip C436FA Chromebook.

Here is the resulting result: Omarchy installed and working.
![Omarchy](./images/omarchy-installed.jpg)

tl;dr

## Resulting Omarchy Install

- The OS is installed on the original 500G SSD (~1.5Gbps)
- The USB-C ports are limited to 5Gbps so for external drives, this yields ~500MB/s sequential reads

## Firmware Update Utility

The original ChromeOS firmware is still available in this repo, in case it had to be reverted to (`./original-firmware/BACKUP-HELIOS-Google_Helios.12672.28.0-2025.12.01.rom`).

**NOTE**: While the battery was disconnected I had to use the original USB-C power adapter to stabilize the system - **No other power source worked!**. I think the requirement was **45W PD**.

I had to revert to Method 2 - Full ROM only (RW_LEGACY blocked), which required disconnecting the battery to remove firmware write protection as seen here:

```bash
# After Developper Mode enabled, which wipes the device
# CTRL+ALT+(F2/->) at login screen, login as chronos
cd
curl -LOf https://mrchromebox.tech/firmware-util.sh 
sudo bash firmware-util.sh
```

Firmware Protection Locked:
![Firmware Protection Locked](./images/C436FA-screenshot.jpg)
Disconnecting the battery:
![Battery Disconnected](./images/disconnect-battery.jpg)

## References

- [MrChromebox Firmware update utility](https://docs.mrchromebox.tech/docs/getting-started.html)
