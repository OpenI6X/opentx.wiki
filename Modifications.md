## ExpressLRS/Crossfire

Connection:
```
TX2  <----> S.Port
GND <----> GND
```
ExpressLRS elrsV3.lua equivalent is build in, no need to copy it to the radio. It can be used to configure both ExpressLRS and Crossfire modules.

## Adjustable backlight level

Wire `PC9` and `BL` pads together.

![hw](https://github.com/OpenI6X/opentx/raw/master/doc/flysky/backlight_mod.jpg?raw=true)


## DFPlayer

Connection:
```
TX4  <----> DFPlayer RX
PC14 <----> DFPlayer BUSY
GND <----> GND
```
Tested DFPlayers:
- AB22A795251 - OK,
- GD3200D - OK,
- MH2024K-24SS - laggy, about 650ms delay, cannot keep up with timer count down, not recommended,
