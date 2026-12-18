# MK903V · Android 7.1.2 firmware

An unofficial Android 7.1.2 port for the **MK903V HDMI stick with an RK3288, 8 GB eMMC and AP6330 Wi-Fi**. Built for digital signage, V14 restores automatic Wi-Fi reconnection after a power cut and provides authorized USB debugging for maintenance. I know this is an old stick but i had 50 of them so it was nice to bring them them back to a usable state.

> [!WARNING]
> **Flashing V14 erases the stick.** The first boot requests a factory wipe. Back up your files, apps and settings, and obtain a working recovery image for your exact board before you start. Flashing an incompatible image can leave the stick unable to boot.

## Check your hardware first

Match the hardware before downloading. The name on the case alone is insufficient.

| Component | Tested configuration |
| --- | --- |
| Board marking | `HCD_MINIPC 2015.12.16` |
| Processor | Rockchip RK3288 |
| Memory | 2 GB RAM |
| Storage | 8 GB eMMC |
| Wi-Fi module | AP6330 |

Check the board marking and wireless module against your unit or its original documentation. **Stop if you cannot confirm a match.** Other board revisions, 16 GB models and different Wi-Fi modules are untested.

## Download and verify

Check [GitHub Releases](https://github.com/omis28ca/MK903V/releases) for the full image. If there is no V14 image attached, the firmware is not available here yet. GitHub’s **Code → Download ZIP** and **Source code** archives cannot be flashed.

| V14 image | Value |
| --- | --- |
| Filename | `MK903V_V14_signage.img` |
| Size | 973,662,680 bytes (about 929 MiB) |
| SHA-256 | `58d4004e89c037755fc488b51ba51872d83bb353ec3374609fe0cad8c1b86da3` |

In PowerShell, run this from the folder containing the extracted `.img` file. Compare all 64 characters, ignoring capitalization. If the hash differs, **do not flash**.

```powershell
Get-FileHash -Algorithm SHA256 .\MK903V_V14_signage.img
```

## What to expect from V14

- **Wi-Fi** uses Android’s supplicant scanner to work around empty hardware scan results on the AP6330. No reconnect app is required. Save your network once after flashing.
- **Startup** shows five dots on black, followed by a silent animation. Android reports the model and default device name as `MK903V`. The expected recovery header starts with `Generic/MK903V/MK903V`.
- **USB debugging** turns back on automatically. A new computer requires approval on the HDMI display. ADB over TCP is disabled by default. For multiple players, assign unique names in your signage software because the fallback serial `MK903V001` can be shared.

> [!IMPORTANT]
> This is a legacy `userdebug` build with [test keys](https://source.android.com/docs/core/ota/sign_builds), [permissive SELinux](https://source.android.com/docs/security/features/selinux) and an Android security patch level of **2017-04-05**. Keep the stick on an isolated network, restrict physical USB access and avoid using sensitive accounts. Choose another build if you need USB debugging to stay off.

## Flash with RKDevTool on Windows

You’ll need the Rockchip USB driver (DriverAssistant), RKDevTool, a USB data cable, stable power and an HDMI display. Have a keyboard or mouse ready for setup. Use a trusted source for the driver and flashing tool.

1. Install the Rockchip driver and open RKDevTool. Connect only one target stick.
2. With the stick powered off, hold **Recovery** while connecting its **OTG** data port to the PC. Apply power as needed for your unit. Release the button when RKDevTool detects **one Loader device**. If it shows no device, ADB or Maskrom, stop and check the cable, port, driver and board-specific instructions.
3. Open **Upgrade Firmware**, click **Firmware** and select the verified `MK903V_V14_signage.img`. Use the full image so boot, recovery and system stay matched.
4. Confirm the target, click **Upgrade** and keep power and USB connected until writing and verification finish. Let the stick reboot and complete the first recovery pass. First startup can take several minutes.

## Check the installation

Connect to Wi-Fi once, wait for setup to finish, then power the stick off completely. Disconnect USB too if it supplies power. Restore power and check that Android rejoins the saved network without pressing **Connect**.

On the V14 test stick, HDMI worked at **1920 × 1080**, Wi-Fi rejoined after about **33 seconds** from a cold start, and USB ADB returned automatically. Timing will vary. Recovery after a router outage, long-duration playback and sustained temperatures still need testing. For signage, start with hardware-decoded 1080p H.264 and test your actual playlist before deploying more units.

For optional checks, install [Android Platform Tools](https://developer.android.com/tools/releases/platform-tools), connect the OTG port and [authorize your computer](https://developer.android.com/tools/adb) on the display.

```shell
adb devices -l
adb shell getprop ro.build.fingerprint
adb shell getprop sys.boot_completed
```

Look for `device`, then `Generic/MK903V/MK903V:7.1.2/NHG47K/V14:userdebug/test-keys`, then `1`.

## Troubleshooting and rollback

| Symptom | What to check |
| --- | --- |
| No HDMI picture | Check the display input, cable and power. Try a known working 1080p display. If ADB was authorized, check whether Android finished booting. |
| Keeps returning to recovery | After the initial wipe, try **Reboot system now** once. If it loops, save the RKDevTool log and photograph **View recovery logs → /cache/recovery/last_log**. Avoid repeated wipes. |
| Wi-Fi needs manual connection | Verify the AP6330 module and V14 fingerprint. Test with a separate hotspot and note whether scanning works and whether manual connection succeeds. |
| ADB says `unauthorized` | Check the HDMI screen for the authorization prompt. Approve only a computer you trust. |

V14 is based on UGOOS UT3S 4.0.0.b firmware. Some vendor apps and the original update endpoint remain. **Avoid donor OTA updates.** To roll back, use a known working full image for your exact board and follow its restoration instructions. Expect another wipe.

[Open an issue](https://github.com/omis28ca/MK903V/issues/new) with your board marking, Wi-Fi chip, flash tool version, build fingerprint, symptoms and relevant log excerpts. Remove passwords, network names, IP and MAC addresses, serial numbers and account details before posting.
