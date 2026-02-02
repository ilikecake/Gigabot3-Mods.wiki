I had some issues with the limit switches on the Y axis hitting things other than what they were supposed to. This would cause the limit switches to trigger prematurely. I could have probably moved things around a bit to stop this from happening, but I noticed that the geometry of this printer is well suited to use optical limit switches for X and Y. To do that I put together a simple PCB to hold the limit switch.

This mod will require some SMT soldering ability.

## Limit Switch Design

This design uses the [Omron EE-SX3350](https://omronfs.omron.com/en_US/ecb/products/pdf/en-ee_sx3350_4350.pdf) photointerrupter. It is mounted on the X and Y motor mounts, and when the carriage or endtruck plate blocks the beam, the endstop triggers.

[<img height="300" alt="image" src="https://github.com/ilikecake/Gigabot3-Mods/blob/main/Optical%20Endstop/PCB_Schematic.jpg"/>](https://github.com/ilikecake/Gigabot3-Mods/blob/main/Optical%20Endstop/PCB_Schematic.jpg)

The output of the endstop is buffered and will be high when the endstop triggers and low otherwise. The sensor will operate with an input voltage of 1.65-5.5V, and the high level signal will equal the input voltage. 

The PCB uses a JST XH connector and the same endstop pinout that I have on my Creality machine. This appears to be sort of a standard pinout and connector.

There is an LED on the board that turns on when the endstop is triggered.

## Parts list

There are two 3D printed parts required per motor.

| Part  | Image |
| ------------- | ------------- |
| Motor mount [stl](https://github.com/ilikecake/Gigabot3-Mods/blob/main/Optical%20Endstop/Motor%20Mount%20-%20Modified.STL),[step](https://github.com/ilikecake/Gigabot3-Mods/blob/main/Optical%20Endstop/Motor%20Mount%20-%20Modified.STEP),[Solidworks](https://github.com/ilikecake/Gigabot3-Mods/blob/main/Optical%20Endstop/Motor%20Mount%20-%20Modified.SLDPRT) | <img height="100" alt="image" src="https://github.com/ilikecake/Gigabot3-Mods/blob/main/Optical%20Endstop/Motor_mount_cad.jpg"/> |
| Endstop mount [stl](https://github.com/ilikecake/Gigabot3-Mods/blob/main/Optical%20Endstop/XY%20Optical%20Endstop%20Mount.STL),[step](https://github.com/ilikecake/Gigabot3-Mods/blob/main/Optical%20Endstop/XY%20Optical%20Endstop%20Mount.STEP),[Solidworks](https://github.com/ilikecake/Gigabot3-Mods/blob/main/Optical%20Endstop/XY%20Optical%20Endstop%20Mount.SLDPRT) | <img height="100" alt="image" src="https://github.com/ilikecake/Gigabot3-Mods/blob/main/Optical%20Endstop/Endstop_mount_cad.jpg"/> |

In addition to the 3D printed parts, you will need the PCB and some hardware.

| Part  | Image | Quantity | Note |
| ------------- | ------------- | ------------- | ------------- |
| [PCB](https://oshpark.com/shared_projects/8IryAIgw) | <img height="100" alt="image" src="https://github.com/ilikecake/Gigabot3-Mods/blob/main/Optical%20Endstop/PCB.jpg"/> | 3 | Gerber files are [here](https://github.com/ilikecake/Gigabot3-Mods/blob/main/Optical%20Endstop/Optical%20Endstop%20V1.zip) if you want to use another PCB house |
| [M3 BHCS, 6mm Length](https://www.mcmaster.com/92095A179/) | <img height="100" alt="image" src="https://github.com/ilikecake/Gigabot3-Mods/blob/main/Optical%20Endstop/M3_BHCS.jpg"/> | 6 | You can use any length between 5 and 11mm here |
| [M3 SHCS, 12mm Length](https://www.mcmaster.com/91292A114/) | <img height="100" alt="image" src="https://github.com/ilikecake/Gigabot3-Mods/blob/main/Optical%20Endstop/M3_SHCS.jpg"/> | 6 | The original parts from my printer were 8mm, which is too short. |
| [#2 Self Tapping Screw, .25in Length](https://www.mcmaster.com/99461A715/) | <img height="100" alt="image" src="https://github.com/ilikecake/Gigabot3-Mods/blob/main/Optical%20Endstop/No2_self_tapping_screw.jpg"/> | 6 |

PCB Bill of Materials:

| Designation  | P/N |
| ------------- | ------------- |
| IC1 | [EE-SX3350](https://www.digikey.com/en/products/detail/omron-electronics-inc-emc-div/EE-SX3350/6579261) |
| IC2 | [SN74LVC1G240DBVR](https://www.digikey.com/en/products/detail/texas-instruments/SN74LVC1G240DBVR/385726) |
| IC3 | [AL5809-15P1](https://www.digikey.com/en/products/detail/diodes-incorporated/AL5809-15P1-7/5030210) |
| X1  | [B3B-XH-A](https://www.digikey.com/en/products/detail/jst-sales-america-inc/B3B-XH-A/1651046) |
| C1  | [Capacitor, .1uF, 805 Package](https://www.digikey.com/en/products/detail/kemet/C0805C104K5RACTU/411169) |
| R1  | [Resistor, 4.7K, 603 Package](https://www.digikey.com/en/products/detail/stackpole-electronics-inc/RMCF0603FT4K70/1760998) |
| R2  | [Resistor, 10K, 603 Package](https://www.digikey.com/en/products/detail/stackpole-electronics-inc/RMCF0603FT10K0/1761235) |
| R3  | [Resistor, 300 Ohm, 603 Package](https://www.digikey.com/en/products/detail/stackpole-electronics-inc/RMCF0603FT300R/1760765) |
| LED1  | [LED, 603 Package](https://www.digikey.com/en/products/detail/ams-osram-usa-inc/LS-Q976-NR-1-0-20-R18/1227986) |

The capacitors, resistors and LED may be different parts as long as they have the same characteristics as given above and a high enough voltage rating.

## Assembly

The basic steps to install the new endstops is given below.

> [!TIP]
> When doing this change, you should check if your motor pulley is rubbing on the frame. If it is rubbing, you will see a bunch of plastic dust where the pulley is getting worn away by the frame, and you may see marks on the aluminum frame. You can also check this by using a straight edge on the bottom of the motor mount with the motor and pulley installed. If the pulley sticks up above the bottom face of the motor mount, it will rub. If your pulleys are rubbing (all three of my pulleys were doing this) you can use washers (I used M4 washers) between the motor and the mount. Assemble the mount with the motor and washers and retest with the straight edge to make sure the pulley is below the top of the motor mount. 
>
>In theory, you can also fix this by moving the pulley up slightly on the motor shaft. The set screws holding the motor shaft to the pulley were too tight for me to detach them. I suspect they were installed with threadlocker.

1. Assemble the PCBs. I suggest soldering everything to the board except IC1 (the optical sensor) and X1 (the connector) first. Make sure that the solder joints are good and everything is aligned right before you install IC1 and X1. Once those two large components are installed, you will have a hard time getting access to rework anything else.

   [<img height="230" alt="image" src="https://github.com/ilikecake/Gigabot3-Mods/blob/main/Optical%20Endstop/PCB_front.jpg" />](https://github.com/ilikecake/Gigabot3-Mods/blob/main/Optical%20Endstop/PCB_front.jpg) [<img height="200" alt="image" src="https://github.com/ilikecake/Gigabot3-Mods/blob/main/Optical%20Endstop/PCB_back.jpg" />](https://github.com/ilikecake/Gigabot3-Mods/blob/main/Optical%20Endstop/PCB_back.jpg)

   [<img height="200" alt="image" src="https://github.com/ilikecake/Gigabot3-Mods/blob/main/Optical%20Endstop/Optical_endstops_assembled.jpg" />](https://github.com/ilikecake/Gigabot3-Mods/blob/main/Optical%20Endstop/Optical_endstops_assembled.jpg)

1. Print the motor mounts and endstop mounts.

1. Tap the motor mounts. You will want to run a M5 tap through the two holes that mount the motor mount to the frame. Also run an M3 tap through the holes that mount the endstop to the motor mount. You only need to tap one set of M3 holes, depending on which motor you are upgrading. I just tapped both sets.

   [<img height="200" alt="image" src="https://github.com/ilikecake/Gigabot3-Mods/blob/main/Optical%20Endstop/Motor_mount_tap_M5.jpg"/>](https://github.com/ilikecake/Gigabot3-Mods/blob/main/Optical%20Endstop/Motor_mount_tap_M5.jpg) [<img height="200" alt="image" src="https://github.com/ilikecake/Gigabot3-Mods/blob/main/Optical%20Endstop/Motor_mount_tap_M3.jpg"/>](https://github.com/ilikecake/Gigabot3-Mods/blob/main/Optical%20Endstop/Motor_mount_tap_M3.jpg)

1. Install the PCB to the endstop mount using two #2 self tapping screws.

   [<img height="200" alt="image" src="https://github.com/ilikecake/Gigabot3-Mods/blob/main/Optical%20Endstop/PCB_to_mount.jpg"/>](https://github.com/ilikecake/Gigabot3-Mods/blob/main/Optical%20Endstop/PCB_to_mount.jpg)

1. Attach the endstop mount to the motor mount using the two M2 screws.

   [<img height="200" alt="image" src="https://github.com/ilikecake/Gigabot3-Mods/blob/main/Optical%20Endstop/PCB_mount_to_motor_mount.jpg"/>](https://github.com/ilikecake/Gigabot3-Mods/blob/main/Optical%20Endstop/PCB_mount_to_motor_mount.jpg)

1. Remove the motor from the old motor mount, and remove the motor and mount from the frame. This involves taking out the two M5 screws that hold the motor to the frame, and then taking out the four M3 screws that hold the motor to the mount. You will probably have an easier time if you remove the belt from the pulley on the motor before trying to detach the motor from the mount. I needed to replace these M3 screws, If the ones you have are >10mm in length you might not need to replace them.

1. Reattach the motor to the new mount. Use the four M3 SCHS screws with a length of >10mm. Make sure the orientation of the motor and end stop are aligned. You want the connector on the motor to be pointed down (Y axis) or to the rear of the machine (X axis). You want the motor connector and endstop to be on the same side of the motor mount.

1. Make sure the belt did not get tangled, and then reinstall it onto the pulley.

1. Reattach the motor to the frame. I chose to use different [M5 SHCS](https://www.mcmaster.com/91292A195/) for this. These screws have a shoulder so that the frame does not bear directly on the threads of the bolt. This is a nice to have, but not really that important. Feel free to use the bolts you removed in the previous step here to reattach the motor mount. Note that you are screwing the M5 screws into plastic, so don't crank down to hard on them.

1. Attach the end stops to the control board. The exact details of this I will leave up to the reader. You need a power (5V), ground, and signal connection. I used some random four conductor wire I had lying around to do this. I crimped an [XH connector](https://www.digikey.com/en/products/detail/jst-sales-america-inc/XHP-3/1651017) to one end to match the wiring of the sensor, and attached the other end to the screw terminals on the control board. You can probably also use endstop wires like [these](https://www.amazon.com/Printer-Endstop-Extension-Cables-Connector/dp/B0G48KMRNQ?s=industrial), but make sure to verify the wire colors and signals.

   [<img height="200" alt="image" src="https://github.com/ilikecake/Gigabot3-Mods/blob/main/Optical%20Endstop/Endstop_wiring.jpg"/>](https://github.com/ilikecake/Gigabot3-Mods/blob/main/Optical%20Endstop/Endstop_wiring.jpg)

1. Update the printer firmware for the new end stop. The mechanical end stop was pulled up by the microcontroller and shorted to ground when the endstop triggered. The new one does not require a pull up/down and is high when the end stop triggers. In Klipper the change looks like this:

   From: `endstop_pin: ^!y_max_endstop`

   To: `endstop_pin: y_max_endstop`

1. Test the endstops. Turn on the machine, this should provide power to the endstops. Do not use the motors until you have completed these tests.

   * Take a piece of paper or something else suitably thin and put it between the two arms of the optical sensor. When you do this, the LED on the PCB should light to indicate the endstop triggered.
   * In the Klipper console, send the command `QUERY_ENDSTOPS` with no end stops triggered. The printer should indicate all end stops are open. Then, trigger the endstop with the paper again and send the `QUERY_ENDSTOPS` command again. The endstop you blocked should indicate triggered.
   * Manually move the gantry and carriage to the endstop (with your hands, don't use the motors yet). Do this slowly in case the plates do not line up with the optical sensor. Verify that the plate goes between the two arms of the optical sensor and does not touch either side. Also verify that the endstop triggers before the plate hits the motor mount.

    Do this with all three endstops.

1. If everything looks good, home the X and Y axes and verify that it works as intended.


