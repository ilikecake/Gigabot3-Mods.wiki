
## Background

The bed temperature sensor is a K-type thermocouple. The default wiring of the printer has the thermocouple wire wrapped with the AC bed power wires from the heated bed to the control box. At the control box, the thermocouple wire is passed to a [small AD8495 amplifier](https://www.adafruit.com/product/1778) and the amplified signal is wired to an analog input on the controller. 

The problem with this is that the signal from a thermocouple is very low magnitude. Running the unamplified signal next to the AC power wires adds in a lot of noise to the signal. This was evident when watching the measured temperature of the bed. With the heater off, the temperature reading was pretty much in-line with the other temperature sensors on the printer. When the bed heater was turned on, the reading started to vary erratically and would eventually cause the firmware to error out.

To fix this, I printed a small case and moved the thermocouple amplifier to the bottom of the build plate frame. I then ran the amplified signal back to the control box and directly into the analog input.

## Parts needed

To perform this upgrade, you will need a few parts.

| Part  | Quantity |
| ------------- | ------------- |
| [Panel mount Thermocouple connector](https://www.digikey.com/en/products/detail/omega/MPJ-K-F/25640644)  | 1 |
| [Wire for amplified signal](https://www.digikey.com/en/products/detail/igus/CF6-02-04/12179258)  | 7ft  |
| [#2 Self Tapping Screw](https://www.mcmaster.com/99461A715/) | 5 |
| [M5 BHCS, 8mm Length](https://www.mcmaster.com/92095A207/) | 2 |
| [M5 T-nuts](https://www.amazon.com/HELIFOUNER-Pieces-2020-Nuts-Assortment/dp/B08CHJMWP5) | 2 |
| a ziptie | 1 |

For the wire, you can probably use any 4-conductor wire that is > 7ft in length. The cable listed above is probably a bit fancier than you need. If you are looking for cheaper 4-conductor shielded cable, find an old USB cable and cut the ends off of that.

In addition, you will need two printed parts for the case. These parts are simple printed parts and do not require support.

| Part  | Link | Quantity |
| ------------- | ------------- | ------------- |
| Case | [stl](https://github.com/ilikecake/Gigabot3-Mods/blob/main/Thermocouple%20Amp/Thermocouple%20Conditioner%20Case.STL) [step](https://github.com/ilikecake/Gigabot3-Mods/blob/main/Thermocouple%20Amp/Thermocouple%20Conditioner%20Case.STEP) [CAD](https://github.com/ilikecake/Gigabot3-Mods/blob/main/Thermocouple%20Amp/Thermocouple%20Conditioner%20Case.SLDPRT)  | 1 |
| Lid | [stl](https://github.com/ilikecake/Gigabot3-Mods/blob/main/Thermocouple%20Amp/Thermocouple%20Conditioner%20Case%20Top.STL) [step](https://github.com/ilikecake/Gigabot3-Mods/blob/main/Thermocouple%20Amp/Thermocouple%20Conditioner%20Case%20Top.STEP) [CAD](https://github.com/ilikecake/Gigabot3-Mods/blob/main/Thermocouple%20Amp/Thermocouple%20Conditioner%20Case%20Top.SLDPRT)  | 1 |


## Steps to update

I didn't take pictures of the printer during this update, but the general steps to perform this upgrade are below.

1. Print the new amplifier box.

1. Remove the old wiring and device

   * Unplug the thermocouple connector at the build plate (the yellow connector) and remove the thermocouple wire from the cable chain all the way back to the control box. Disconnect the thermocouple wire from the amplifier inside the box, and set it aside. This wire will not be used anymore.
   * Remove the wires that go between the thermocouple amplifier and the main controller. Note which wire goes where for this step.
   * Remove the small amplifier from the control box. For me, it was attached to a wireway cover with double-stick tape.

1. Prepare the control box end of the cable.

   * Strip off enough of the outer insulation from the cable so that the wires can reach the connector on the mainboard. You want to leave the insulation intact where it goes through the black cord grips on the bottom of the control box, but after it enters the box, the outer insulation should be mostly stripped away.
   * If you are using a shielded cable, clip the shield so that ~.5" or so of shield is left exposed. Then using some sort of poking tool, unbraid the insulation and bunch it up into a cylinder on one side of the wires. Solder a length of wire to the shield, and use heatshrink to protect the joint. The other side of this wire should end at a ring or spade terminal plugged into the ground screw terminals at the 24V power supply.
   * Terminate the wires to the control board. There are three wires needed: Power (red), Ground (black), and Signal. I terminated the wires in a three position [Molex SL](https://www.digikey.com/en/products/detail/molex/0050579003/115005) plug. Any plug with a .1" spacing will work here.
   * Lay the connector in the cable chain and wire guides and make sure you have enough wire to get all the way to the end of the wireway on the underside of the print bed. Cut off any extra wire.

1. Assemble the amplifier box.

   * The cable needs to be soldered to the amplifier board after it is inserted through the hole in the amplifier box. If there are pins on the amplifier board output, remove those now. Leave the screw terminal block alone.
   * Strip an inch or so of outer insulation off the cable. If you are using a shielded cable, remove the shield also.
   * Solder the wires from the cable to the amplifier board, matching the wire colors to the markings on the board.
   * Attach the amplifier to the box using two #2 self tapping screws.
   * Insert a ziptie into the slot around where the wire enters the box. Zip it tight to keep the cable from sliding around.
   * Attach the thermocouple connector to the box. Slide the body of the connector in from the outside, and then push the metal clip around the body of the connector from the inside. The clip should grab on the ridges of the connector and hold it in place.
   * Using a small length of thermocouple wire, attach the thermocouple connector to the amplifier inside the box.
   * Attach the lid on the box using the other three #2 self tapping screws.

1. Final installation

   * Place the amplifier box on the aluminum rail at the far end of wireway. This should let the cable to directly enter the wireway. Attach the thermocouple box to the rail with the two M5 screws and T-nuts.
   * Run the cable back through the wireways and cable chain to the control box.
   * Run the cable through one of the cord grips in the bottom of the control box. In my case, I had some extras because I removed some other sensors from the printer.I suggest not running the cable through the same cord grip that holds the 120VAC wiring to the heated bed.
   * Connect the cable wires to the control box and the shield wire to the ground screw terminal of the power supply.

1. Testing

   * Verify that the wires are properly connected and power on the printer. You should see ambient temperature measured on the bed sensor.
   * Command a temperature of 30C on the bed and watch the response of the sensor. The temperature should smoothly rise to 30C.
   * Perform a [PID calibration](https://www.klipper3d.org/Config_checks.html). In Klipper, this involves sending a `PID_CALIBRATE HEATER=heater_bed TARGET=60` command and waiting for it to complete. It may take a while with this large print bed. When the command completes, it will output new P, I, and D constants that can be entered into firmware. 