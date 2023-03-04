# Supported Modules

* rapidFIRE - full control (supports selecting rapidFIRE mode 1, 2 or legacy mode)
* Steadyview - full control (supports selecting Mix 1, 2, 3 or Diversity mode)
* Steadyview-X - full control (does NOT support selecting Mix 1, 2, 3 or Diversity mode, this is a limitation of the software UART used to program the module)
* TBS Fusion - limited to switch mode (i.e. only can select 1 of 8 favourite channels)
* Any module that allows selecting 1 of 8 channels with the buttons on other goggles

# Hardware mods

The branch [analog-module-control](https://github.com/pkendall64/hdzero-goggle/tree/analog-module-control) allows you to control the channel using the HDZero goggles in the same way as with digital i.e. using the jog dial to select the channel or even using the goggles ELRS backpack function.

For this to work, you need to solder 3 small wires to your module bay as follows...

<img src="https://user-images.githubusercontent.com/512740/222871212-501fdc95-3ad2-4755-8397-0f39fa480cfb.png" width="300">
<img src="https://user-images.githubusercontent.com/512740/222871226-daae6215-8919-4412-bac8-daae1195ace4.png" width="400">

Solder 3 enamelled copper wires (or other small gauge wire) to the 3 pins show on the connector that plugs into the HDZero goggles.

Then route the wires to the other side of the board being careful to leave space for the screw heads and keeping the wires away from where the module will press down on the board.

Solder the wires to the 9-pin module connecter in the positions shown. Feed the `Pin 2` wire under the module connector and solder to the connector leg.

Thats all thats needed for the hardware side of the things.

# Firmware Mods

The firmware can be built yourself if you're ok with that or can be downloaded from github by visiting https://github.com/pkendall64/hdzero-goggle/actions?query=branch%3Aanalog-module-control and selecting the top entry and downloading the `HDZERO_GOGGLE-xxxxxxx.bin` and flashing to your goggles.

Once you have the firmware flashed there will be an extra entry on the main menu, `Module Bay`. This will allow you to select the type of module and any other settings supported by that specific module.

If you have a TBS Fusion or an older module that allows channel selection using the buttons on Fatshark goggles, that selecting `Switch` as the module type will allow that same behaviour and the channels will be labelled `X1` thru `X8`.

| rapidFIRE | Steadyview |
| --- | --- |
| <img src="https://user-images.githubusercontent.com/512740/222875579-43ca1903-0e96-4e1d-ac12-ac3a2f109d16.png" width="400"> | <img src="https://user-images.githubusercontent.com/512740/222931743-ec66467a-d381-4967-8c69-67e31b2721fe.png" width="400"> |


