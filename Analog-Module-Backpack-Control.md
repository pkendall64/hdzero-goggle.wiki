# Hardware mods

The branch [analog-module-control](https://github.com/pkendall64/hdzero-goggle/tree/analog-module-control) allows you to control the channel using the HDZero goggles in the same way as with digital i.e. using the jog dial to select the channel or even using the goggles ELRS backpack function.

For this to work, you need to solder 3 small wires to your module bay as follows...

![IMG_0311 Medium](https://user-images.githubusercontent.com/512740/222871212-501fdc95-3ad2-4755-8397-0f39fa480cfb.png | width=250)
![IMG_0310 Medium](https://user-images.githubusercontent.com/512740/222871226-daae6215-8919-4412-bac8-daae1195ace4.png | width=250)

Solder 3 enamelled copper wires (or other small gauge wire) to the 3 pins show on the connector that plugs into the HDZero goggles.

Then route the wires to the other side of the board being careful to leave space for the screw heads and keeping the wires away from where the module will press down on the board.

Solder the wires to the 9-pin module connecter in the positions shown. Feed the `Pin 2` wire under the module connector and solder to the connector leg.

Thats all thats needed for the hardware side of the things.

# Firmware Mods

The firmware can be built yourself if you're ok with that or can be downloaded from github by visiting https://github.com/pkendall64/hdzero-goggle/actions?query=branch%3Aanalog-module-control and selecting the top entry and downloading the `HDZERO_GOGGLE-xxxxxxx.bin` and flashing to your goggles.

# Supported Modules

* rapidFIRE - full control (supports selecting rapidFIRE mode 1, 2 or legacy mode)
* Steadyview or Steadyview-X - full control (supports selecting Mix 1, 2, 3 or Diversity mode)
* TBS Fusion - limited to switch mode (i.e. only can select 1 of 8 favourite channels)
* Any module that allows selecting 1 of 8 channels with the buttons on other goggles
