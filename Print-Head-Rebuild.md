The stock print head is a direct drive dual extruder print head based on the E3d V6 hot end. It uses 2.85mm filament. We had all sorts of problems with this print head. As shipped, some of the parts of the head were 3D printed parts, and were definitely not strong enough to handle the load. I had to replace these parts several times as they cracked. Later in its life, some sort of calametous event occured during a print that damaged the hotend fans.

I considered modifying this print head to correct some of the shortcomings of the stock design, and it also appears that Re3D now has a machined version of this print head available on their website (for $$$$) that would probably work a lot better than the 3D printed design. However, even if this print head was working perfectly, it is a pretty old design by now, and it appears that there are more robust designs available today.

## Voron Stealthburner

I decided to go with a slightly modified [Voron Stealthburner](https://vorondesign.com/voron_stealthburner) print head as an update for this printer. This toolhead appears to be pretty well thought out and popular enough that finding parts and info for it should not be too difficult. The Stealthburner is designed to mount to the Voron X-axis linear rail, so mounting it to the carriage on the Gigabot will require a few modified parts.

Switching to this toolhead has a few implications:
* The filament diameter is now 1.75mm. This appears to be the more common size anyway, so this change should not really affect too much, it will probably require new filament guide tubes and filament-out sensors.
* The Stealthburner is not really designed to be a dual extruder. I was never really a fan of the dual extruder setup for this printer, so loosing that functionality does not really bother me.

## Bed Probe

Another big thing I wanted with these updates was to implement a bed probe. The large build plate on the Gigabot was tough to get exactly level, and dialing in the first layer was very tricky. I am hoping that a bed probe will help with this. The Voron toolhead has a mount point for a bed sensor behind the hot end. However, because of how the toolhead needs to mount on the Gigabot carriage, that location is not ideal.

I decided instead to go with a 'tap' bed sensor for this. This sensor uses a linear rail that allows the entire toolhead to move up and down a bit, along with magnets and an optical sensor to use the print nozzle itself as the bed sensor. When the nozzle hits the bed, it pushes the entire toolhead up and triggers a switch that indicates the nozzle has touched the bed. This base design is here. While the base design would probably have fit, I liked the more compact design of the [machined version](https://www.chaoticlab.com/products/cnc-voron-tap), so I went with that for this build.