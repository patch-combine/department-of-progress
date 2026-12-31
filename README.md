# Department of Progress

Firmware for the Department of Progress, a one-knob, 4hp generative sequencer by Patch Combine.

This repository holds the released firmware files.

https://patchcombine.com

## What is here

| File                                            | What                                                         |
| ----------------------------------------------- | ------------------------------------------------------------ |
| `firmware/department-of-progress-<version>.bin` | One file per released version                                |
| `manifest.json`                                 | The list of all versions, with size and SHA-256 of each file |
| `CHANGELOG.md`                                  | What changed in each version                                 |

## Versions

- `0.3.0` is a stable version.
- `0.3.0-rc.1` is a release candidate: a version that is being tried before it becomes `0.3.0`. Load one if you want to help try it; otherwise always take the newest stable version.

## Updating a module

### Via the browser

Open https://patchcombine.com/configure and connect the module with a USB-C data cable. The app shows which version the module runs, offers the newest one and leads you through the update.

### By hand

You need a USB-C data cable and `dfu-util` (macOS: `brew install dfu-util`; Linux: your package manager; Windows: see below).

1. Download the file of the version you want from `firmware/`.
2. Switch the case off. Lift the module out far enough to reach the USB-C socket at its back. The power cable can stay on.
3. Hold the top knob down, plug the USB cable into the module, and keep holding for 2 seconds. The module is in update mode once an LED on the front blinks three times and then all lights go dark.
4. Check that the computer sees it. This must list `[0483:df11]` with `alt=0`:

   ```
   dfu-util -l
   ```

5. Load the firmware, with the name of your file:

   ```
   dfu-util -d 0483:df11 -a 0 -s 0x08000000 -D department-of-progress-0.1.0.bin
   ```

   It ends with "File downloaded successfully".

6. Unplug the USB cable and switch the case on. The module has to lose all power to leave update mode.

Your settings, preset slots and the module's pitch tuning stay as they were: they are kept in a part of the memory that this command does not write.

> [!WARNING]
> Never erase the module's whole memory. Each module carries its own pitch tuning, measured when it was built. Erasing removes it for good. Use the command in step 5 exactly as it is written: no `:mass-erase`, `:force` or `:unprotect`, no address other than `0x08000000`, no setting other than `-a 0`. In any other tool, such as STM32CubeProgrammer, never use "full chip erase" or "erase all".

### If the lights do not blink when you hold the knob

The firmware on the module is broken, for example because an update was cut off. Update mode can still be reached: with the module unplugged, fit a jumper on the two pins marked DFU on the main board, plug the USB cable in, take the jumper off, and go on from step 4.

### Windows

It's a little trickier on Windows. `dfu-util` must be downloaded manually and you need to install the WinUSB driver, if you don't have it yet.

1. Get `dfu-util` from https://dfu-util.sourceforge.net/releases/ and unpack it. The program is `dfu-util.exe` in the folder `win64`. Put the firmware file into the same folder.
2. Install the driver: put the module in update mode (step 3 above), run Zadig (https://zadig.akeo.ie), choose "STM32 BOOTLOADER" in its list, choose "WinUSB" as the driver and click "Install Driver".
3. Open the Command Prompt in that folder and go on from step 4 above. The commands are the same:

   ```
   dfu-util.exe -l
   dfu-util.exe -d 0483:df11 -a 0 -s 0x08000000 -D department-of-progress-0.1.0.bin
   ```
