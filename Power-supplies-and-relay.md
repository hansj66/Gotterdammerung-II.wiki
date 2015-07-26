## Never leave your printer unattended ! A thermistor failure or SSR failure will most likely result in thermal runaway and a fire.

and ...

## Beware of counterfeit relays on eBay. They will fail well below the rating of the original product and will start a fire if the power is not disconnected.
(http://canada.ul.com/safetyalerts/ul-warns-of-solid-state-relay-with-counterfeit-ul-recognition-mark-release-13pn-52/)

Meltdown of counterfeit relay at 24V / 10A. This one failed _shut_, so the microcontroller was not able to cut power to the heat bed.

![](http://www.timeexpander.com/wordpress/wp-content/uploads/SSR_a.jpg)

![](http://www.timeexpander.com/wordpress/wp-content/uploads/SSR_b.jpg)


#Power Supplies
_**WARNING: 120V/220V line current can be lethal**_. The generic power supply units are not intended as end consumer products. If you are not comfortable wiring these yourself, then use one or two ATX power supplies instead. 
When using ATX supplies, keep in mind that they have to be enabled by grounding the PS_ON pin on the ATX connector. ATX supplies will work nicely, but you will not be able to run / accelerate the stepper motors as fast as with a 24V supply.

##Parts (Generic power supplies)
* 1 x 24V 15A Generic power supply
* 1 x 24V 10A Generic power supply
* 2 x [Generic Power Mount (big) - for 10/15A supply] (https://github.com/hansj66/Gotterdammerung-II/blob/master/printed_parts/production/STL/Generic_Power_Mount_Big.stl) - or (depending on the type of power supply)
* 2 x [Generic Power Mount (small) - for lower than 10A generic supply] (https://github.com/hansj66/Gotterdammerung-II/blob/master/printed_parts/production/STL/Generic_Power_Mount_Small.stl)
* 4 x 10mm M4 screws.
* 3 x 10mm M3 screws.
* 4 * 15 mm M8 bolts

These brackets should be printed in a plastic that will not deform if the power supply gets warm (ABS or Nylon).

##Steps (Generic power supplies)
* Check that you can insert the screws in the power supply mounting holes without feeling any resistance. This is CRITICAL (If you use screws that are too long, you can create a short circuit on the inside of the power supply. This can result in a fire or worse)
* Mount two brackets on each power supply and use the two free M8 bolts and T-nuts in the lower inside frame to fasten in place.
* Mount each power supplies, by using 2 M8 bolts as shown in the picture below.

![Brackets](http://www.timeexpander.com/wordpress/wp-content/uploads/P11.jpg)

![Power supplies](http://www.timeexpander.com/wordpress/wp-content/uploads/P12.jpg)

##Parts (ATX)
* 2 x ATX Power supplies
* 2 x extra t-nuts for each ATX (inserted in the upper track in one of the lower aluminium profiles

(one set for each ATX supply)
* 2 x [ATX Power Mount 1] (https://github.com/hansj66/Gotterdammerung-II/blob/master/printed_parts/production/STL/ATX_Power_Mount_1.stl)
* 1 x [ATX Power Mount 2] (https://github.com/hansj66/Gotterdammerung-II/blob/master/printed_parts/production//STL/ATX_Power_Mount_2.stl)
* 1 x [ATX Power Mount 3] (https://github.com/hansj66/Gotterdammerung-II/blob/master/printed_parts/production//STL/ATX_Power_Mount_3.stl)
* ATX Power supply
* 2 x extra T-nuts that has to be inserted in the upper track of one of the bottom aluminium profiles (left or right)
* 10 x 15mm M3 bolts
* 2 x 15mm M8 bolts.

##Steps (ATX)

* Parts #2 & #3 must be mounted on the rear of the ATX supply, using two M3 bolts for each part
* Mount one ex of part #1 on each side of ATX, using 3 M3 bolts for each part
* Mount the whole assembly between the bottom and middle aluminium profile (left or right)

#Solid State Relay

##Parts
* 1 x SSR-40 DD (or equivalent) Solid State Relay
* 2 x 15mm M8 bolts
* 2 x [Relay Brackets] (https://github.com/hansj66/Gotterdammerung-II/blob/master/printed_parts/production/STL/Relay_Bracket.stl)
 
##Steps
* Mount the SSR with the two bolts through the relay brackets in the left upper track on the bottom left aluminium profile.
