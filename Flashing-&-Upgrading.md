
# Flashing radio

Note that you cannot use the Flysky updater for this task. The easiest way to flash the radio is by means of the DFU bootloader, embedded in the microprocessor. This method doesn't need additional hardware.

## Backup original firmware

`dfu-util -s 0x08000000:leave -a 0 -U backup.bin`

## First time DFU (coming from original firmware)

To enter DFU mode for the first time you will need to open the radio and jump two pads labeled R53:

![](https://github.com/OpenI6X/opentx/raw/master/doc/flysky/dfu_jump_r53.jpg)

Connect the radio to the computer with the provided USB cable and turn it on. A new device will appear called "STM32 BOOTLOADER".<br>
If you have trouble seeing new device, you may need to install drivers:
* Official STM32 ones: https://www.st.com/en/development-tools/stm32cubeprog.html,
* or Zadig: https://www.hanselman.com/blog/how-to-fix-dfuutil-stm-winusb-zadig-bootloaders-and-other-firmware-flashing-issues-on-windows

## Flash using EdgeTX buddy webpage

1. Enter DFU mode.
2. Go to https://buddy.edgetx.org
3. Choose "Local file" and drag'n'drop .bin file.
4. Click "Flash via USB" and choose STM32 BOOTLOADER device.
5. Click "next" and "Start flashing". Wait for the whole process to finish. Done!

## Flashing on Linux
`dfu-util -s 0x08000000:leave -a 0 -D firmware.bin`

## Alternatively flash using STM32 CubeProgrammer/Geehy DFUProgrammer/QMK Toolbox

- For STM32 MCU, first you will need to install the [STM32CubeProgrammer](https://www.st.com/en/development-tools/stm32cubeprog.html) in your computer.<br>
- For APM32 MCU install the [Geehy DFUDriver & DFUProgrammer](https://www.geehy.com/support/apm32/?id=383).<br>
- You may also try to use [QMK Toolbox](https://github.com/qmk/qmk_toolbox).

Open the STM32 CubeProgrammer. Select USB in the dropdown from the right, then press Connect.

First, make a backup of your firmware. Fill in: Address: 0x08000000 Size: 0x20000, then press Read, then Save As...

![](https://github.com/OpenI6X/opentx/raw/master/doc/flysky/stm32cubeprogrammer.jpg)

Keep in mind that your settings won't be backed up and will be lost.

Once you've saved the backup .bin, select Open File tab and select the .bin you downloaded from this repository. Finally press "Download". Wait for the process to finish. Disconnect and power cycle the radio. Don't forget to remove the jump on R53. Enjoy OpenI6X.

## Upgrading already installed firmware

The process is the same, but you don't need to open the radio and jump the pads.<br>
**Start DFU bootloader mode using trims and Power switch** - Push both the two inner horizontal trim buttons together and power on the radio.

## Restoring original firmware
Do the same steps as in [Upgrading already installed firmware](##upgrading-already-installed-firmware), but flash your backup. If you don't have one, see our [Discord](https://discord.gg/3vKfYNTVa2) or [Telegram](https://t.me/otx_flysky_i6x) and ask other users for copy.

