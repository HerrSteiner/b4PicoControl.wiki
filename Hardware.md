b4PicoControl is based on a Xiao SAMD21 microcontroller which offers up to 11 analog inputs. It is programmed via the Arduino 2 IDE, the firmware is in the repository as Arduino project. The main work is done by the library _Control Surface_ which needs to be installed first: [https://github.com/tttapa/Control-Surface](https://github.com/tttapa/Control-Surface)

The 3D printed stand is shared as standRev3.stl file which should be easy to be imported in your slicer program to produce the GCode for your 3D printer.

b4PicoControl features 4 potentiometers and one force sensor. They take their input from the 3.3 Volt pin of the SAMD21 and their outputs go into the individual ADC channels.

![b4PicoControl schematic](https://github.com/HerrSteiner/b4PicoControl/blob/c0914c5c403256390b75db893689dddf89f03472/documentation/schematic.png)

