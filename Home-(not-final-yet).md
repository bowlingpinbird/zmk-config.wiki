# bowlingpinbird/zmk-config
Repository for ZMK firmware - made with [ZMK](https://zmk.dev/docs)

***

## echeveria split v1
Arisu-inspired split keyboard w/ knob
fyi for building this keyboard: I have files for a base made from stacked acrylic 3.0mm plates, but it's **extremely** scuffed. I'll include it here and link to it some time not now it's 9:20 and I can't be bothered to upload it)

Firmware: go to the Actions tab in the top and find the latest workflow run with a green check mark. Under "Artifacts", download the firmware file, and then extract the .uf2 files to some random place. [Instructions for how to flash a nice!nano](https://nicekeyboards.com/docs/nice-nano/getting-started#flashing-firmware-and-bootloaders) if you're using that microcontroller (this firmware only really works with the nice!nano, lemme know if you're going to use a pro-micro of sorts for QMK firmware)

Keyboard layout editor (not indicative of the layout in the firmware because I'm too lazy to update everything, you can see the keymap in the echeveria.keymap file lolol): [left](http://www.keyboard-layout-editor.com/#/gists/d7927f2077a2a1f0f8b42b8ed267a253) | [right](http://www.keyboard-layout-editor.com/#/gists/735ff046c914f822397af023a4270797)

### Parts (links are where I got my parts, there may be better places)
* 1 pair of the pcbs obviously 
* 2 [nice!nano v2 microcontrollers](https://typeractive.xyz/products/nice-nano) --> free shipping :D (any pro-micro compatible microcontroller will fit, but the zmk firmware is for bluetooth with the nice!nano. i.e. with the pro-micro you'll have to use QMK instead)
* 2 rechargeable batteries ([typeractive](https://typeractive.xyz/products/) has some, I'd recommend getting the JST-PH connectors so you can remove the batteries easily)
* 2 pairs of [machine sockets and pins for microcontroller](https://typeractive.xyz/products/machine-sockets-and-pins) (optional, lets you remove the microcontroller from the board without desoldering but kinda janky with soldering bc the part of the pins that bulge out don't fit tightly into the holes in the pcb)
* 67 MX-compatible switches
* 67 [hot-swap sockets](https://www.amazon.com/gp/product/B096WZ6TJ5/ref=ox_sc_act_title_3?smid=A3HH0O874SI0OR&psc=1)
* 68 1N4148 diodes
* 1 EC11 rotary encoder and knob
* 5 2u screw-in/pcb-mount stabilizers
* keycaps (check the KLE layouts above to verify that there's enough of the specific sizes in the set)
* push button for reset (optional, can just use tweezers to short the contacts)

### Tools
* soldering iron and solder
* flush cutters
* tweezers
