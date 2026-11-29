# InfoClock32-misc

## Introduction
This repository contains miscellaneous files useful in conjunction with the infoclock32 as developed by Bartek:
https://github.com/bartoszbielawski/infoclock32
Many thanks to Bartek who initially created such a clock for the ESP8266 microcontroller quite some years ago and now took the project one step further by using the ESP32 controllers enabling much more nice features as the initial infoclock.
Please refer to the link above for the detailed description of this project with sources and generated target code for four popular variants of the ESP32 family.

## 3D printing
The supplied CAD files, stl files and Creality 3D project files allow to 3D print a case for the infoclock32 using the ESP32-C3 (SuperMini) micro controller.
It is not necessary to use the Creality projects, published here, if you want to use another 3D printing environment, just import the stl files in the slicer that comes with your 3D printer.

I have created these CAD files using FreeCAD version 1.1. The InfoClock_Body.FCStd files have been designed fully parametrically using a spreadsheet to dynamically enable modifying the design with minimal chance of breaking it.
I have tested these designs using hyper PET-G printed on a low-cost Creality K1SE 3D printer without any assembly issues.

## Assembly
The clock body is printed as 2 equal parts that are designed to be pressed together forming a compact enclosure.
The case, InfoClockCPUHolder, for the ESP32-C3 (SuperMini) micro controller allows to insert the microcontroller sideways with the DuPont cables sticking-out of one side and the USB-C connector on top. This InfoClockCPUHolder can then be inserted in one of the clock body parts facing backwards such that the USB-C is visible trough one of the holes in the rear of the clock body.

### Procedure
1. Solder the 2 rows of 8 male pins on the bottom (no components) of the ESP32 C3
2. One one of the two, 4 module displays, see details section, unsolder the (bent) 5 pin male connector pointing outward and after cleaning solder the original or a similar 5 pin male connector to bottom of the circuit at the original location and with the pins bent inwards.

***Image of the original Display Module***
<img width="864" height="518" alt="DisplayModule" src="https://github.com/user-attachments/assets/170cacfa-fb9d-4696-a6fc-bf6d89ba757d" />
3. On the second 4 module display bend the five connector pins such that they can be soldered in the free holes of the number one display
4. Connect the supplied 20cm female-female DuPont wire flat-cable to the display module header and attach the cable to the rear of the display circuit with a tye-wrap.

***Image of the Display Module with the re-positioned 5 pin header and the DuPont cable in place and secured***
<img width="2048" height="1537" alt="DisplayModule2" src="https://github.com/user-attachments/assets/a6ed9bb1-8c3e-4b12-b01b-bbf437275690" />
5. Feed the display flat-cable through the 2nd or 3rd hole of the clock body and slide the display circuit-board in the front profile of the clock-body. Optionally insert the optical filter, see below, in the 3mm wide profile at the very front of the clock-body.

***Image of the display being inserted in the clock body***
<img width="2048" height="1537" alt="DisplayInsertion" src="https://github.com/user-attachments/assets/1e802f91-e254-48bf-b8d5-305fb4e3f7c7" />

6. Guide the free side of the display DuPont cable to reach the outside through the rear tunnel of the clock body and connect the female DuPont connectors to the ESP32 C3 according to table 1 below. 

***Image of the ESP32 C3 with the  Dupond wires connected to it***
<img width="1537" height="2048" alt="ESP32C3" src="https://github.com/user-attachments/assets/2d204512-00fe-4f1a-8e3a-21ff804a995b" />

7. Slide the ESP32 C3 module in the InfoClockCPUHolder with its USB-C plug facing upward. Take care to guide the DuPont pins and cables while pushing the ESP32 C3 module in.

***Image of the ESP32 C3 Insertion in the InfoClockCPUHolder***
<img width="2048" height="1537" alt="CPUHolder" src="https://github.com/user-attachments/assets/3135dd2a-2ec0-4132-968a-70c850c3cf50" />

8. Now carefully push the InfoClockCPUHolder into the rear tunnel with the USB-C plug facing backward until it is visible through one of the rear panel holes.
9. Now slide the other clock body part over the other side of the display (and optional optical filter) and press both clock body together and solidly attach them using two (270mm long) M3 threads and M3 nuts.

## Optional Optical Filter
The main clock body was also designed to optionally support the use of a 3mm plexiglass optical display filter to enhance the display contrast. The 3mm thick filter dimensions should measure 34 x 266mm for a good fit.
You should select a type of plexiglass with a fairly high optical transmission factor with a color that matches that of the display modules used.

## Some details
The clock uses two cascaded, 4 module MAX7219 LED dot matrix display modules driven over an SPI bus by the microcontroller.
Note: the display is powered by a 5V supply in contrast to the optional (i2c) sensor modules that all use 3.3V.

## Disclaimer
In spite of my efforts to create a useful 3D printable project for the infoclock32 (variant ESP32-C3), I cannot guarantee that the margins I used will generate a fitting (usable) design using your 3D printer with your filament used.
