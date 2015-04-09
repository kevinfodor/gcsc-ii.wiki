![http://gcsc-ii.googlecode.com/git/images/wiki/gcsc-ii_pcb_both_grey_annotated.jpg](http://gcsc-ii.googlecode.com/git/images/wiki/gcsc-ii_pcb_both_grey_annotated.jpg)

# Introduction #

The Grade Crossing Signal Controller - II (GCSC-II) is a small open source electronic controller designed to operate a demonstration [railroad crossing signal](http://www.kevinmfodor.com/home/My-Blog/operatingrailroadsignalcrossing-ii) I built. The crossing signal itself stands about 76" tall and features two automotive trailer lights for lamps, an operating bell and distinctive crossbucks which are similar to a prototype railroad crossing. The controller described on this site is used to drive the lamps and bell to simulate a typical railroad crossing signal operation both visually through flashing lamps and audibly through the striking of a bell.



There are many who have designed flasher circuits for railroad crossing signals similar to this one. Many are designed around discrete components such as resistors, capacitors an perhaps a few comparitors and/or inverters. Other use timer chips such as the ubiquitos LM555 (as I did in a previous design). Others yet use small microcontrollers. This design uses the latter, a small microcontroller to provide the logic and sequencing required to drive the signal lamps and bell. The use of a microcontroller offers the flexibility of software programmability and low part cost to arrive at what I feel is an effective, easy to build solution.



I have posted this controller on this site in hopes that it may help others who may be trying to design something similar. My hope is that the work here may be useful to someone who perhaps uses it as is or decides to modify it in some way that it helps them to accomplish whatever goal they had for their own purpose without all the effort required as if they had to start from scratch.



This site contains all of the documentation, source code, schematic and PCB files necessary to build this controller (Rev.B). Please seek the Wiki for more details.



As a secondary goal, I also designed this board to be used as a fully functional and flexible PIC12 development board. The PCB silkscreen is well documented showing all the pin names and contains lots of holes for jumpers. The board can also be used directly with the PICKit3 programmer from Microchip via the ICSP header. It also has it's own 5V switching power supply on board. So basically all you need to do is provide power and your off and running.



Note: In case your wondering about all the mention of "II" as in GCSC-II, this is a complete re-design of my earlier breadboard attempt found [here on my site](http://www.kevinmfodor.com/home/model-railroading-projects/railroad-crossing-signal). Much has changed since then. This is a very easy to build and very low-cost implementation of that control circuit.



I hope people find this useful. Please feel free to email me or contribute in anyway.

# Programmed Features #

The controller as implemented has the following programmed features that can be modified through software:



  * Signal flahes two 12VDC-2A automotive lamps (trailer tailights) and strikes a bell every 0.7 seconds.
  * Bell strike is in sync with each lamp flash. Bell strike is a 10 msec pulse to the 12 VDC bell.
  * Signal is triggered via an optoisolated pushbutton mounted on the signal mast and/or triggered via the expansion connector.
  * Active-low input trigger for actuating the signal, debounced to 200 msec to prevent false presses.
  * "short press" of pushbutton (< 1.5 seconds) actuates signal for 30 seconds or until another press cancels the signal.
  * "long press" of pushbutton (>1.5 seconds) actuates the signal and keeps it on indefinately or until another press cancells the signal.

# Hardware Features #

In addition to being a specific purposed controller, this PCB has been designed to also be used as a development system for a wide variety of 8-pin Microchip PIC microcontrollers. The PCB itself has the following PIC microcontroller development features:



  * Intended to be powered by a 12 VDC Power Supply (~5A) or lawn tractor/motorcycle battery.
  * Based on the [Microchip](http://www.microchip.com/) [PIC12F508](http://www.microchip.com/wwwproducts/Devices.aspx?dDocName=en020094) 8-pin, 8-bit 768-byte FLASH, 25-byte microcontroller running at internal clock of 4 MHZ. Howevber can operate and program all 8-pin Microchip PIC12 microcontrollers up through the [PIC12F1840](http://www.microchip.com/wwwproducts/Devices.aspx?dDocName=en549758) on the high end.
  * Features and on-board 5VDC switching voltage regulator capable of delivering 5V @ 100 mA to on board (or external) peripherals.
  * Low stand-by operating current (< 10 mA)
  * Input power supply is reverse polarity protected.
  * LED indicator for 5 VDC power supply (green)
  * One active-low optoisolated input.
  * Three red LED indicators for outputs.
  * Three high-power [MOSFET](http://www.onsemi.com/pub_link/Collateral/NTD4906N-D.PDF) output circuits driven from GPIO pins capable of switching maximum 14A continuous, 54A peak (with heatsinks).
  * Two output [MOSFET](http://www.onsemi.com/pub_link/Collateral/NTD4906N-D.PDF)s (2A-Lamps) capabale of driving high current resistive load.
  * One output [MOSFET](http://www.onsemi.com/pub_link/Collateral/NTD4906N-D.PDF) (2A-Bell) capable of driving a high current inductive load (includes flyback diode).
  * Large gauge power supply and signal output Molex connectors (0.156" pitch) capable of handling up to 7A of current.
  * Fully silkscreened PCB with all connections, pins and parts clearly labeled.
  * Placement for optional breakout headers for all eight microcontroller pins and input/output circuits.
  * Placement for optional ICSP header for in-circuit programming of the microcontroller using a low cost [PICKit3](http://www.microchip.com/stellent/idcplg?IdcService=SS_GET_PAGE&nodeId=1406&dDocName=en538340&redirects=pickit3) programmer and [Microchip](http://microchip.com/) [MPLAB-X IDE](http://www.microchip.com/pagehandler/en-us/family/mplabx/) development tool suite (free tools).
  * Cut-trace pads to disconnect input and output circuits from the microcontroller (see bottom of PCB) to support future designs.
  * 3-pin expansion connector with GND, +5V and trigger signal.
  * Mounting holes for four #4-40 screws and standoffs.