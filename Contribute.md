## Info for developers
### ST-Link pinout 

![ST-Link pinout](https://raw.githubusercontent.com/marianomd/opentx/2.3_M0/doc/flysky/flysky-i6x%20st-link%20pinout%20small.png)

### Compile
`docker run --rm -it -e "BOARD_NAME=I6X" -e "CMAKE_FLAGS=PCB=I6X HELI=NO GVARS=NO LUA_COMPILER=NO MULTIMODULE=NO PCBI6X_ELRSV2=NO DEBUG=YES" -v $PWD:/opentx vitass/opentx-fw-build`

### Flash
`sudo st-flash write <file_to_flash>.bin 0x08000000`

### Debug serial port
Located @PA9 pin

`sudo cat /dev/ttyUSB0 115200`
