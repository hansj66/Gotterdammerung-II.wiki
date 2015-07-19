#Y Wiring and Firmware

At this point, you should probably print and have 20 - 30 cable clamps ready (https://github.com/hansj66/Gotterdammerung-II/blob/master/printed_parts/production/STL/Cable_clamp.stl). 

##Firmware, power and display

* Connect the display cables to EXP1 and EXP2, according to the description in the Rumba Wiki (http://reprap.org/wiki/RUMBA#Smart_Controller_.28optional.29).
* Connect the output from the smallest 24V PS to the "MAIN-PWR" and "HB-PWR" (12V...36V) in on the Rumba Board. Observe polarity !
* Install the Rumba USB Driver (http://reprap.org/wiki/RUMBA#RUMBA_USB_Driver_for_Windows).
* Download the Marlin source code from https://github.com/MarlinFirmware/Marlin and replace the configuration.h file with the GD3 configuration file.
* Connect the Rumba board to the PC via the USB.
* Apply power to the Rumba board. Observe that the Power LED on the Rumba board is lit.
* Compile marlin in the Arduino IDe and upload the compiled firmware to the Rumba board.  After uploading, your display and controller should be functional.
* Adjust the VRef on each stepper controller to approximately 0,6V. This can be measured between power ground (negative) and the trimpot wheel.

Switch off / disconnect power before proceeding to the next point.

##Stepper motors
* Wire the front left stepper motor to the "X" stepper port. Measure continuity between two wires leading from the stepper and wire these to 1A/1B. Wire the remaining pair to 2A/2B. Polarity is not important. (We also may have to switch these around if it turns out that the stepper is moving in the wrong direction).
* Wire the front right stepper motor to the "Y" stepper port, using the same procedure.
* Wire the Z stepper to the "Z" stepper port, using the same procedure.
* Wire the extruder stepper to the "E1" stepper port, using the same procedure.


##Heated build platform
* Wire the extruder heater cartridge to HE0 (polarity is not important).
* Wire "HB-OUT" to the 3-32V input of the SSR. Observe polarity !
* Connect the HBP power leads in series with the 24V output on the big power supply and the the 5-60V terminals of the SSR.

##Fans
If one or more of your fans are 12V, you will need to add a series resistor before connecting it to a higher voltage. Knowing the ratd voltage and current consumption of the fan, you can calculate te resistance. Use ohms law to calculate the necessary series resistor.

* Wire the extruder fan (The one mounted to the aluminum heatsink on the E3D) directly to the 24V. Observe polarity. The fan should be blowing air towards the heat sink.
* Wire the impeller fan (via a series resistor in case of a 12V fan) in series with a toggle switch to the 24V power supply. 

##Thermistors
* Wire the extruder thermistor to "T0". Polarity is not important.
* Wire the HBP thermistor to "THB".

##End stops
* Wire the x endstop to "X-"
* Wire the y endstop to "Y-"
* Wire the z endstop to "Z-"
