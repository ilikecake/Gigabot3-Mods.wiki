# Background

The [stock firmware](https://re3d.zendesk.com/hc/en-us/articles/360037959331-Gigabot-Firmware-Installation) running on the device is based on [Marlin](https://marlinfw.org/) 1.1, and is a bit old. While I am a fan of the philosophy of 'if it ain't broke, don't fix it' I need some new features in the firmware to do the rest of the mods that I want. Namely, I need the ability to add a bed probe for mesh bed leveling. I will also likely need to update the extrusion settings based on whatever mods I make to the extruder/hotend.

I considered updating the the latest Marlin release, but when looking into it a bit more, it appears that [Klipper](https://www.klipper3d.org/) might end up being a better choice for a firmware update. This is because most of the complicated calculations are offloaded to a Raspberry Pi, and the control board is simply a big expander that connects to all the motors, endstops, etc... Adding new features will therefore generally not require an update to the control board firmware, just an updated config file. If I am going to be tinkering with these new features, that seems like a good idea. It also appears that Klipper is the firmware of choice for a lot of other custom 3D printer builds, so hopefully there will be more support options when I get stuck.

# Original firmware conversion

Before adding in any fancy new features, I built a config file for Klipper that implements the features of the stock Gigabot. You can find that file [here](https://github.com/ilikecake/Gigabot3-Mods/blob/main/Klipper%20Config/base-config.cfg).

The control board for this printer is the Azteeg X3 pro made by Panucatt devices. It appears that the company that made this board is out of business, but with the help of the wayback machine, I was able to get the wiring diagrams of this board. It is based on the ATMega 2560, which is a pretty standard CPU for the time this printer was made.

# Firmware installation

To get the Klipper firmware running, I did the following.

1. Obtain a Raspberry Pi and install Mainsail OS.
   - I used a Raspberry Pi 3 B+. This seems to work fine, but appears to be on the low end of the recommended specs. I would suggest not going with a Pi that is slower than this.
   - Follow the instructions [here](https://docs-os.mainsail.xyz/) to install Mainsail OS on the Pi.

1. SSH into the RPi
1. Plug the USB cable from the mainboard into the Pi. Note that the USB port on the printer mainboard will supply power on the 5V line, even though it is supposed to be a device. This can cause weird issues and possibly damage the Pi. To fix this, I used a small piece of Kapton tape to cover the 5V pin on the USB-A connector on the cable that plugs into the Pi. You could also strip the insulation and cut the 5V wire in the USB cable.
1. Determine the port ID using [these instructions](https://www.klipper3d.org/FAQ.html#wheres-my-serial-port).
1. Run `make menuconfig` to open the menu to set MCU settings.
   - Micro-controller Architecture: `Atmega AVR`
   - Processor model: `atmega2560`
   - Note: I had to set my locale before this command would work. Do this using `sudo raspi-config`
1. run `make` to build the MCU firmware.
1. Stop the Klipper service: `sudo service klipper stop`
1. Flash the MCU: `make flash FLASH_DEVICE=<your port ID>`.
1. Check the output of avrdude to make sure the flash was successful.
1. Start Klipper again: ` sudo service klipper start`
1. Connect the RPi to your local network and navigate to its IP address.
1. In the MainsailOS interface, you can copy/paste the above config file onto the device and reset Klipper.
