## Info for developers
### ST-Link pinout 

![ST-Link pinout](https://raw.githubusercontent.com/marianomd/opentx/2.3_M0/doc/flysky/flysky-i6x%20st-link%20pinout%20small.png)

### Build time options


| Option                 | Values                               | Description                                                               |
|------------------------|--------------------------------------|---------------------------------------------------------------------------|
| `DFPLAYER`             | `NO`/`YES`                           | Enable DFPlayer Voice support (Since 1.11.0+)                                    |
| `FLYSKY_GIMBAL`        | `NO`/`YES`                           | Enable FlySky [FS-HZCZ03-ADJ](https://www.flysky-cn.com/hzczspecifications) gimbal support (Since 1.11.0+)         |
| `PCBI6X_ELRSV3`        | `NO`/`YES`                           | Enable ExpressLRS  config tool                                            |
| `PCBI6X_INAV`          | `NO`/`YES`                           | Enable INAV Lite radar screen                                             
| `PCBI6X_USB_VBUS`      | `NO`/`YES`                           | Enables detection of USB connection and removes main screen popup `USB Connect` option for USB_VBUS mod          |
| ~~`PCBI6X_BACKLIGHT_MOD`~~ | ~~`NO`/`YES`~~                          | ~~Adds support for for backlight mod.~~ Always enabled. (Since 1.11.0+) |
| `PCBI6X_USB_MSD`       | `NO`/`YES`                           | Enables USB Mass Storage mode. Currently forced to `YES` in CmakeList.txt |
| `AFHDS2A_LQI_CH`       | 1-17                                 | Injects RSSI at channel, default: 17                                      |
| `CRSF_UNINVERTED`      | `NO`/`YES`                           | Disbale inversion of CRSF port, useful if you want to use ExpressLRS RX as TX option.                                     |
| `PPM_UNIT`             | `US`/`PERCENT_PREC0`/`PERCENT_PREC1` | Channel value unit                                                        |
| `DEBUG`                | `NO`/`YES`                           | Enable DEBUG serial output                                                |
| `GVARS`                | `NO`/`YES`                           | Enable Global Variables                                                   |
| `HELI`                 | `NO`/`YES`                           | Enable Heli menu                                                          |


### Compile
`docker run --rm -it -e "BOARD_NAME=i6x" -e "CMAKE_FLAGS=PCB=I6X HELI=NO GVARS=YES LUA_COMPILER=NO MULTIMODULE=NO PCBI6X_ELRSV3=NO DEBUG=NO" -v ${PWD}:/opentx ajjjjjjjj/opentx-docker-i6x`

Images to use:

`ajjjjjjjj/opentx-docker-i6x` - to compile using GCC 12.2 with LTO, this is current default.

`vitass/opentx-fw-build` - to compile older versions (1.8.0 and older) using GCC 4.7.

### Flash
ST-Link: `sudo st-flash write <file_to_flash>.bin 0x08000000`

USB DFU Mode: `dfu-util -a0 -s 0x08000000:leave -d 0483:df11 -D <file_to_flash>.bin`

### Debug serial port
Located at `PA9` TX,`PA10` RX pins.

I recommend CuteCom or:
`sudo cat /dev/ttyUSB0 115200`
