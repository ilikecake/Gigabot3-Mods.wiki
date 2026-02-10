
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

In addition, there are two parts needed for the amplifier case.

| Part  | Quantity |
| ------------- | ------------- |
| Case  | 1 |
| Lid  | 1  |


## Steps to update

I didn't take pictures of the printer during this update, but the general steps to perform this upgrade are below.

1. Print the new amplifier box.

1. Remove the old wiring and device

   * Unplug the thermocouple connector at the build plate (the yellow connector) and remove the thermocouple wire from the cable chain all the way back to the control box. Disconnect the thermocouple wire from the amplifier inside the box, and set it aside. This wire will not be used anymore.
   * Remove the wires that go between the thermocouple amplifier and the main controler. Note which wire goes where for this step.
   * Remove the small amplifier from the control box. For me, it was attached to a wireway cover with double-stick tape.

1. Assembly the amplifier box.

   * Attach the amplifier to the box using two #2 self tapping screws.
   * Attach the 