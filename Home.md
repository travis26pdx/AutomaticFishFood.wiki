Welcome to the Automatic Fish Feeder wiki! This wiki is to centralize all documentation for the Fish Feeder project.

## Overview

We all love our pets and want to take care of them as best as we can. Sometimes life gets busy and we might forget to do some of the repetitive tasks needed to care for our pets like a simple feeding. An automatic fish feeder could be attached to the edge of almost any fish tank and be programmed to automatically dispense a specific amount of fish food at repeating intervals. The remaining time until the next feeding and amount of food to dispense would be shown on a small display. Two buttons would be present to control both the interval time and amount of food to be dispensed.

## Technical Description

The Automatic Fish Feeder is controlled by an ATmega328p-pu microprocessor programmed using the Arduino IDE, and can be programmed in circuit.  A servo motor rotates an auger after a timer finishes a set interval.  This interval can be adjusted by the user via a single button, and is adjusted in 12 hour intervals, from 12 hours up to 72 hours.  The user can cause an immediate feed event by holding down the button for 1 second (1000 ms).  An OLED display shows the time remaining until the next feed event. The device can be powered by any mini-USB cable input that delivers 5V, such as one connected to a standard phone charger or computer USB port.

## Block Diagram

![Block Diagram](https://github.com/travis26pdx/AutomaticFishFood/blob/main/FF_blockdiagram.PNG)

## 

## Links

* [Product Design Specification](https://github.com/travis26pdx/AutomaticFishFood/wiki/Product-Design-Specification)
* [Decision Matrix](https://github.com/travis26pdx/AutomaticFishFood/blob/main/Team6_HW5_Decision.pdf)
* [Functional Decomposition](https://github.com/travis26pdx/AutomaticFishFood/blob/main/Team6_Functional_Decomposition.pdf)
* [Parts List / BOM](https://github.com/travis26pdx/AutomaticFishFood/wiki/Parts-List)
* [Schematic](https://github.com/travis26pdx/AutomaticFishFood/blob/schematic/team6_schematic_v0.3.pdf)
* [Printed Circuit Board (PCB)](https://github.com/travis26pdx/AutomaticFishFood/blob/main/FF_PCB.PNG)
* [Code](https://github.com/travis26pdx/AutomaticFishFood/blob/main/FishFood.ino)
* [KiCAD Project File](https://github.com/travis26pdx/AutomaticFishFood/blob/main/FishFood_kicad.zip)
* [Project License](https://github.com/travis26pdx/AutomaticFishFood/blob/main/LICENSE)
