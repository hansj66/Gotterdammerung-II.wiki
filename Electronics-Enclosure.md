#Electronics Enclosure

##Parts
* 1 x Aluminum Project Box Enclosure 68x145x200mm
* 8 x original enclosure screws
* 8 x 16mm M3 screws
* 2 x 16mm M8 bolts
* 1 x [Back Panel 1] (https://github.com/hansj66/Gotterdammerung-II/blob/master/printed_parts/production/STL/BackPanel1.stl)
* 2 x [Back Panel 2] (https://github.com/hansj66/Gotterdammerung-II/blob/master/printed_parts/production/STL/BackPanel2.stl)
* 2 x [Back Panel 3] (https://github.com/hansj66/Gotterdammerung-II/blob/master/printed_parts/production/STL/BackPanel3.stl)
* 1 x [Back Panel 4] (https://github.com/hansj66/Gotterdammerung-II/blob/master/printed_parts/production/STL/BackPanel4.stl)

##Steps
* Assemble 1 x panel1, 1 x panel 2 and 1 x panel 3, using 4 x M3 screws.
* Assemble 4 x panel1, 1 x panel 2 and 1 x panel 3, using 4 x M3 screws.
* Mount assembled panels to the bottom half of the electronics enclosure, using 4 x screws.
* Mount top half of enclosure, using 4 x screws

![Panels](http://www.timeexpander.com/wordpress/wp-content/uploads/P27.jpg)
![Enclosure](http://www.timeexpander.com/wordpress/wp-content/uploads/P28.jpg)
![Mounted Panels](http://www.timeexpander.com/wordpress/wp-content/uploads/P29.jpg)

#Rumba board

##Parts

* 1 x Rumba board
* 4 x M3 20mm screws 
* 4 x M3 lock nuts
* 4 x [PCB Standoff] (https://github.com/hansj66/Gotterdammerung-II/blob/master/printed_parts/production/STL/PCB_Standoff.stl)
* 4 X DRV8825 stepper driver
* 4 x heatsinks for DRV8825

##Steps

* Position the Rumba board in the center of the enclosure and mark the position of the mounting holes with a Sharpie pen. Remove the board and drill M3/M4 sized holes in the bottom of the enclosure.
* Remove the protective film over the dip switches under the stepper controllers

![Panels](http://www.timeexpander.com/wordpress/wp-content/uploads/P53.jpg)

* The correct dip switch positions are given in the picture below. If the dip switches are oriented differently on your board, ignore the labels and just make sure that the switch switches are in the same position as in the picture below.
(Some cards come with the dip switches mounted the wrong way.). Using the labels in the switch bank in the picture the switch settings hould be 1: off, 2: off, 3: on

![Panels](http://www.timeexpander.com/wordpress/wp-content/uploads/P54.jpg)

* Attach a heatsink to the heatpad on the underside of the DRV8825 board (Do not attach it to the top of the IC - _Or do attach to the top: See http://forum.arduino.cc/index.php?topic=283957.0 for why some people think both sides are OK._). 

![Panels](http://www.timeexpander.com/wordpress/wp-content/uploads/P55.jpg)

* Insert the stepper drivers into the board. Note the orientation of the IC on top of the DRV8825. If you insert them the wrong way, they _will_ blow. (In the picture below, I have chosen the E1 extruder. The default configuration uses the E0 extruder)

![Panels](http://www.timeexpander.com/wordpress/wp-content/uploads/P56.jpg)

* Mount the board inside the enclosure, using four standoffs, four M3 20mm screws and four lock nuts.

![Panels](http://www.timeexpander.com/wordpress/wp-content/uploads/P57.jpg)

* Mount enclosure to lower aluminum profile, using 2 x M8 screws.

![Finished Enclosure](http://www.timeexpander.com/wordpress/wp-content/uploads/P30.jpg)
