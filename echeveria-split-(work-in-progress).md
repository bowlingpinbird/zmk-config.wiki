Arisu-inspired split keyboard w/ knob named after a genus of succulents because why not

## Building
### Parts

links are where I got my parts, there may be better places
* 1 pair of the pcbs obviously 
* 2 [nice!nano v2 microcontrollers](https://typeractive.xyz/products/nice-nano) --> free shipping :D (see the note about microcontrollers in [Firmware](https://github.com/bowlingpinbird/zmk-config/wiki/echeveria-split-(work-in-progress)#firmware))
* 2 rechargeable batteries ([typeractive](https://typeractive.xyz/collections/all) has some, I'd recommend getting the JST-PH connectors so you can disconnectthe batteries easily)
* 2 pairs of [machine sockets and pins for microcontroller](https://typeractive.xyz/products/machine-sockets-and-pins) (optional, lets you remove the microcontroller from the board without desoldering, but kinda janky with soldering bc the part of the pins that bulge out don't fit tightly into the holes in the pcb)
* 67 MX-compatible switches
* 67 [hot-swap sockets](https://www.amazon.com/gp/product/B096WZ6TJ5/ref=ox_sc_act_title_3?smid=A3HH0O874SI0OR&psc=1)
* 68 [1N4148 diodes](https://keeb.io/collections/diy-parts/products/1n4148-diodes) --> no free shipping :(
* 1 [EC11 rotary encoder](https://keeb.io/products/rotary-encoder-ec11) and [knob](https://keeb.io/collections/diy-parts/products/rotary-encoder-knob-ec11)
* 5 2u screw-in/pcb-mount stabilizers ([set from Amazon](https://www.amazon.com/gp/product/B09ZV32GC5/ref=ewc_pr_img_1?smid=A2D2ZUZD9IEPI6&psc=1))
* keycaps (Check the KLE layouts above to verify that there's enough of the specific sizes in the set. [Here's the set I got](https://www.amazon.com/gp/product/B0965HK9SQ/ref=ewc_pr_img_4?smid=A257ALKOU7JKIJ&psc=1))
* push button for reset (optional, can just use tweezers to short the contacts. I didn't get these bc Amazon only had massive packs and I don't need 118 extra buttons. If you want them, they look like [this](https://www.amazon.com/QTEATAK-Momentary-Tactile-Button-Switch/dp/B07VSNN9S2/ref=sr_1_20?crid=35A8W4N1RAXIS&keywords=push+button&qid=1659760714&sprefix=push+but%2Caps%2C163&sr=8-20))

**fyi about a case/base**: I made design files for a base made from stacked acrylic 3.0mm plates, but it's **extremely** scuffed. I'll include it here and link to it some time not now it's 10:30 and I can't be bothered to upload it. I also designed switch plates and a spacer in between with 1.5mm acrylic and 2.0mm acrylic, respectively, but I didn't order them since they were way too expensive so I can't say how good/bad they fit. Might be easier if you just plop the entire keyboard into a cardboard box, but the acrylic does look very nice

### Tools
* soldering iron and solder
* flush cutters
* tweezers unless you want to perish in frustration from handling tiny parts

### Assembly

Start by flashing the microcontroller (MCU) with the firmware to make sure it's not broken (see [Firmware](https://github.com/bowlingpinbird/zmk-config/wiki/echeveria-split-(work-in-progress)#firmware)) for how to do that)

1. Bend the diode legs so they can slide into the holes of the footprints labeled with D_SOMETHING (alot of them are backwards because I was too lazy to flip them all around one by one 👍 ). Stick them through and  **MAKE SURE THE BLACK BAND ON THE DIODE IS FACING IN THE DIRECTION OF THE SQUARE HOLE IN THE PCB/THE THICKER BLACK LINE OF THE FOOTPRINT.** In most of the diodes, the band faces down. (It doesn't matter which side of the PCB the diode is on, as long as the black band is in the right side. imo it looks cleaner with the diodes on the front.) After sticking the diode legs through the holes, bend the legs back so they stay in place.
2. Solder on the diodes. Cut off the rest of the diode leg with flush cutters.
3. If you got machine sockets and pins: Place the sockets in a line of holes on the side of the rectangle in the corner of the PCB, with the black sockets on the **back** of the PCB (the side with art), and stretch a piece of tape over it to hold it upright. Adjust the angle of the sockets by pushing the tape down on one end or the other to make sure the sockets are perpendicular to the PCB. Solder the sockets in from the front of the PCB.
--You could put the microcontroller on the front of the PCB, just that it'd be facing down and you won't be able to see the status LEDs. I designed it with the MCU facing down so it'd look cool in the acrylic base ehhhhhhhhhhhhhh kinda pointless
4. If you don't have machine sockets and pins: Take the pins that came with the microcontroller, and stick the long end in the PCB. Solder it and cut off the excess with the flush cutters. Solder the MCU to the short pins. 

_**TO DO: finish assembly instructions**_

## Firmware
**Firmware made with** [ZMK](https://zmk.dev/docs) for use with the nice!nano v2

How to get said firmware: go to the [Actions](https://github.com/bowlingpinbird/zmk-config/actions) tab in the top and find the latest workflow run with a green check mark. Under "Artifacts", download the firmware file, and then extract the .uf2 files to some random place. [Instructions for how to flash a nice!nano](https://nicekeyboards.com/docs/nice-nano/getting-started#flashing-firmware-and-bootloaders) if you're using that microcontroller

_**Note about microcontrollers**: The PCB is compatible with any Pro-Micro compatible microcontroller, like the Pro-Micro, Bit-C, Elite-C, etc. However, this ZMK firmware is designed for use with the nice!nano specifically for the Bluetooth connection. Ngl, the nice!nano is 3 times as expensive as some of the other non-wireless microcontrollers that'll require 2 USB-C cables for connecting both halves. If you go with the other ones, they're usually compatible with QMK and lemme know so we can set up something for QMK._

## Keymap
**Keyboard layout editor**: [left](http://www.keyboard-layout-editor.com/#/gists/d7927f2077a2a1f0f8b42b8ed267a253) | [right](http://www.keyboard-layout-editor.com/#/gists/735ff046c914f822397af023a4270797) --> not indicative of the layout in the firmware, you can see the keymap in the [echeveria.keymap](https://github.com/bowlingpinbird/zmk-config/blob/master/config/boards/shields/echeveria/echeveria.keymap) file

If you want to make your own keymap, you can fork this repository and then change the .keymap file. Every time you commit a change, it'll auto run the GitHub Actions workflow and make the firmware. Tbh I haven't figured out how forking or cloning for git really works yet... 