# RGBtoHDMI CDTV v2 Quick Start Guide

Scan the following QR code to get a link to this page:

![](https://github.com/solarmon/RGBtoHDMI-CDTV-v2/blob/main/RGBtoHDMI-CDTV-v2-Quick-Start-Guide.png)

https://github.com/solarmon/RGBtoHDMI-CDTV-v2/wiki/RGBtoHDMI-CDTV-v2-Quick-Start-Guide

# Requirements

The solution does **NOT** come with a Raspberry Pi, so you will need:

* A Raspberry Pi Zero, one of:

  - Rasberry Pi Zero **1.3** (No Wireless, No Header)
  - Rasberry Pi Zero **W** (**W**ireless, No Header)
  - Rasberry Pi Zero **WH** (**W**ireless, **H**eader)
  - Rasberry Pi Zero **2 W** (Version **2** **W**ireless) - requires at least **20211224_c97f06a** stable or **beta51** beta release

**Note:** The RGBtoHDMI solution does not use or require wireless, but getting the WH version may be the easiest and most convenient. If there is no header, you will have to source and solder it on yourself.

* Micro SD card
  - for use in the Raspberry Pi for the firmware and for storing screen captures. (**DOWN** (SW2) button to take a screen capture)
  - The RGBtoHDMI Raspberry Pi software takes up less than 50MB of space, so most micro SD card storage sizes will be suitable.

# Preparing the micro SD card

* Make sure the micro SD card is formatted as FAT32.

* Download the latest Raspberry Pi **stable** firmware from:

https://github.com/hoglet67/RGBtoHDMI/releases

or the **beta** releases from:

https://github.com/IanSB/RGBtoHDMI/releases

At least **20211224_c97f06a** stable or **beta51** beta release is currently required for a **Raspberry Pi Zero 2 W** 

* Unzip the file and copy the whole contents of it to the root of the micro SD card.

# Audio Support

If you have the audio add-on board installed on your RGBtoHDMI board, then you need firmware that supports it.

Further details about RGBtoHDMI audio support can be found at:

https://github.com/hoglet67/RGBtoHDMI/wiki/Audio

Beta 66 firmware is the minimum required to support audio - get it from:

https://github.com/IanSB/RGBtoHDMI/releases

However, for three button support, the config needs to be changed manually to:

```
cpld_single_button_mode=0
simple_single_button_mode=0
```

However, Alpha 67A firmware, fixes this three button issue, and no config changes are required - get it from:

https://github.com/IanSB/RGBtoHDMI/issues/43

# Button Mode

The RGBtoHDMI CDTV v2 boards have three buttons. By default the RGBtoHDMI firmware is configured to work in **3 Button Mode**. However, this applies to the CPLD based models:

* RGBtoHDMI CDTV v2 (TQFP)
* RGBtoHDMI CDTV v2 (PLCC)

For the **SOIC** based model:

* RGBtoHDMI CDTV v2 (SOIC)

you will need to make a small config change to enable 3 button support. Otherwise, it will work in **Single Button Mode**.

Edit the `Profiles/Default.txt` on the SD card and set the `single_button_mode` value to `1`:

`single_button_mode=1`

# Pi Orientation

Please make sure you orientate the Pi correctly on to the RGBtoHDMI board, otherwise you may damage it.

* If present, remove the M2.5 screw from the hex standoff.
* Mount the Pi facing down on to the Pi header, with the ports facing towards the inside of the board.
* Screw back the M.25 screw back to secure the Pi in position.

![](https://github.com/solarmon/RGBtoHDMI-CDTV-v2/blob/main/Installation/RGBtoHDMI%20CDTV%20v2%20-%20Pi%20Orientation.JPG)

# Installation

## HDMI FFC Flex Connector ##

* Connect the Mini HDMI FPV cable and connector 

Pull out the **black retaining clip** before inserting the Mini HDMI FPV flex cable (20pin 0.5mm pitch, **opposite** side connector) into the FPV20 connector. The contacts on the FPV flex cable should be facing up. Once insert then push in the **black retaining clip** so that it locks in.

Connector the Mini HDMI connector in to the Pi and fold in the flex cable underneath it.

![](https://github.com/solarmon/RGBtoHDMI-CDTV-v2/blob/main/Installation/RGBtoHDMI%20CDTV%20v2%20-%20Mini%20HDMI%20FPV%20Connector%20-%20Above%20-%20Close.JPG)

![](https://github.com/solarmon/RGBtoHDMI-CDTV-v2/blob/main/Installation/RGBtoHDMI%20CDTV%20v2%20-%20Mini%20HDMI%20FPV%20Connector%20-%20Side.JPG)

![](https://github.com/solarmon/RGBtoHDMI-CDTV-v2/blob/main/Installation/RGBtoHDMI%20CDTV%20v2%20-%20Mini%20HDMI%20FPV%20Connector%20-%20Above.JPG)



## Side Flex Cables ##

* Take 2 x 30cm flex cables (18pin 1mm pitch, same side connector), make sure:

  * the upper/outer flex cable (for mouse/joystick ports adapter) has the contacts facing up and the blue marker face down/in
  * the lower/inner flex cable (for Denise adapter) has the contacts facing down and the blue marker facing up/out).

* Important: make a note of which is which for installation of the other end further down.

![](https://github.com/solarmon/RGBtoHDMI-CDTV-v2/blob/main/Installation/RGBtoHDMI%20CDTV%20v2%20-%20Side%20Flex%20Connectors.JPG)

## RGBtoHDMI CDTV Board

* Remove the existing Video Slot board - unscrewing any existing screws holding it in.
* I would recommend inserting the flex cables in the connectors first, before trying to insert the main board.
* Connect the Denise adapter cable first in to FFC1 connector:

![](https://github.com/solarmon/RGBtoHDMI-CDTV-v2/blob/main/Installation/RGBtoHDMI%20CDTV%20v2%20-%20Main%20Board%20-%20Denise%20Adapter%20Cable.JPG)

* Then connect the mouse/joystick adapter flex cable (18pin 1mm pitch, same side connector) in to FFC2 connector:

* Make sure the **black retaining clips** are fully push in - **NOT like in this picture**:

![](https://github.com/solarmon/RGBtoHDMI-CDTV-v2/blob/main/Installation/RGBtoHDMI%20CDTV%20v2%20-%20Main%20Board%20-%20Both%20Flex%20Cables.JPG)

But like in this picture:

![](https://github.com/solarmon/RGBtoHDMI-CDTV-v2/blob/main/Installation/RGBtoHDMI%20CDTV%20v2%20-%20Main%20Board%20-%20Both%20Flex%20Close.JPG)

* When inserting the RGBtoHDMI board, make sure it is inserted in to the plastic guide slot on each side.

* Be careful to make sure all of the flex cable is inside, so that it does not get pinched and damaged when pushing the RGBtoHDMI board all the way in.

In this picture it is not inside the CDTV case, so it will get pinched:

![](https://github.com/solarmon/RGBtoHDMI-CDTV-v2/blob/main/Installation/RGBtoHDMI%20CDTV%20v2%20-%20Main%20Board%20-%20Flex%20Cable%20Warning%201.JPG)

The flex cables should be inside the CDTV case before fully inserting the main board:

![](https://github.com/solarmon/RGBtoHDMI-CDTV-v2/blob/main/Installation/RGBtoHDMI%20CDTV%20v2%20-%20Main%20Board%20-%20Flex%20Cable%20Warning%202.JPG)

* Push the RGBtoHDMI board all the way in and you should feel it seat into the Video Slot connector. Secure the board with the two original screws, if they exist.



![](https://github.com/solarmon/RGBtoHDMI-CDTV-v2/blob/main/Installation/RGBtoHDMI%20CDTV%20v2%20-%20Main%20Board%20-%20Inserted.JPG)



## Denise Breakout Board

* Remove the Denise chip using an appropriate chip remover tool.
* Put the Denise chip in to the Denise breakout board, making sure the orientation is correct - the notch should be on the end opposite the FFC connector.
* Insert the Denise breakout board on to the Denise socket, making sure that the FFC connector end is facing the rear of the CDTV.  
* When connecting the FFC Flex cable to the FFC connector the **blue** side of it must be facing **up**.

![](https://github.com/solarmon/RGBtoHDMI-CDTV-v2/blob/main/Installation/RGBtoHDMI%20CDTV%20v2%20-%20Denise%20Adapter%20-%20Flex%20Connector.JPG)

* Connect the 10cm Dupont cable between JP15 on the Denise adapter and the JP15 on the CDTV motherboard.

![](https://github.com/solarmon/RGBtoHDMI-CDTV-v2/blob/main/Installation/RGBtoHDMI%20CDTV%20v2%20-%20Denise%20Adapter%20-%20Flex%20Connector%20and%20JP15%20Cable.JPG)

## Mouse and Joystick Adapter
* Remove U75 chip (using suitable chip removal tools and techniques) and put in the Mouse/Joystick adapter board, making note of the orientation.
* Put the U75 chip in to the Mouse/Joystick adapter socket, making note of the orientation.
* Connect the third flex cable (18pin 1mm pitch, same side connector) to the FFC18 connector, making sure the blue marker is facing up, and the **black retaining clip** is fully closed. 

![](https://github.com/solarmon/RGBtoHDMI-CDTV-v2/blob/main/Installation/RGBtoHDMI%20CDTV%20v2%20-%20Mouse%20Joystick%20Adapter.JPG)

## Flex Cable Extender

* The other end of the flex cable from the Mouse/Joystick adapter needs to be connected to the FFC extender board. You will have to fold the flex cable so that it orientated correctly.


![](https://github.com/solarmon/RGBtoHDMI-CDTV-v2/blob/main/Installation/RGBtoHDMI%20CDTV%20v2%20-%20FFC%20Extender%20-%20Close.JPG)

* Both flex cables for the Mouse/Joystick port should be connected to the FFC extender board with the blue marker facing down on the connecttor.

* Make sure the **black retaining clips** are fully inserted, **NOT like in this picture**:

![](https://github.com/solarmon/RGBtoHDMI-CDTV-v2/blob/main/Installation/RGBtoHDMI%20CDTV%20v2%20-%20FFC%20Extender%20-%20Below.JPG)

* The fully assembled Mouse/Joystick adapter, flex cables and extender boards should look like this:

![](https://github.com/solarmon/RGBtoHDMI-CDTV-v2/blob/main/Installation/RGBtoHDMI%20CDTV%20v2%20-%20Mouse%20Joystick%20Adapter%20-%20Complete.jpg)

## Full Assembled

* This is how it should look when fully assembled:

![](https://github.com/solarmon/RGBtoHDMI-CDTV-v2/blob/main/Installation/RGBtoHDMI%20CDTV%20v2%20-%20Fully%20Assembled.JPG)

* If all connected up correctly, when powered on, you should have the Red LED light up for +5V and the Yellow LED light up for +3.3V from the Pi. (Note: the 3.3V LED is a bit dim, so you may need to look closely).

![](https://github.com/solarmon/RGBtoHDMI-CDTV-v2/blob/main/Installation/RGBtoHDMI%20CDTV%20v2%20-%20Main%20Board%20-%20LEDs.JPG)

# JP15 Toggle Switch

* Make sure you set the JP15 toggle switch to:

  * **UP** - for **A500** mode - which will boot to the **Kickstart ROM**.
  * **DOWN** - for **CDTV** mode - which will boot the **extended ROM**.

# CPLD Recovery Menu

**This step is required only if the CPLD chip has not already been programmed.**

If the CPLD chip has not been previously programmed, when you boot up the Pi (with HDMI connected) you should see the CPLD Recovery screen appear.

![](https://github.com/solarmon/RGBtoHDMI/blob/main/CPLD/CPLD-Recovery-Menu.jpg)

Note: Sometimes the recovery menu does not appear (screen is blank) you need to reboot again until it does appear. However, sometimes it can still stay blank even after a reboot. **BUT you can still program it by doing the button menu actions blindly.**

• You should see the CPLD Recovery screen.
* Use **UP** and **DOWN** buttons to highlight `6-12_BIT_RGB_CPLD_v92` (or `6-12_BIT_RGB_CPLD_v94` in newer versions)
* **SELECT** button press to select `6-12_BIT_RGB_CPLD_v92` (or `6-12_BIT_RGB_CPLD_v94` in newer versions)
* **SELECT** button select again to confirm

It should cycle through these different actions:
- Erasing
- Programming
- Verifying
- Reboot

Once the CPLD chip is programmed, you can now proceed with the initial setup and configuration.

# Profile selection

By default, the RGBtoHDMI does not have the right profile for use in an Amiga. You need to make sure the `Amiga` profile is used.

Press the **MENU** button to access the OSD menu.

* In the OSD menu, use **DOWN**/**UP** buttons to got to **Profile**.
- **SELECT** button press to select **Profile**. 
- **DOWN**/**UP** buttons until it changes to `Amiga`. (Default is `Acorn Electron`, so it should be the next one).
- **SELECT** button to go back up the OSD menu.

# Auto Calibrate Video Settings

Even when the correct **Amiga** profile is used, it is may not be calibrated for your Amiga. An auto calibration is required.

 - In the OSD menu, use **DOWN**/**UP** buttons until you get to "**Auto Calibrate Video Settings**" 
 - **SELECT** button to select it.
 - **SELECT** button again to confirm.

# Save configuration

Make sure the changes have been saved to your Raspberry Pi.

- In the OSD menu, Use **DOWN**/**UP** buttons until you get to "**Save Configuration**"
* **SELECT** button press to select "**Save Configuration**"
* **DOWN**/**UP** buttons to get to 'Return' and long press to exit the OSD menu.

# Serial Output

There is a Serial Output port that can be used to get debug status and information from the RGBtoHDMI firmware. This info can be used when submitting a support ticket. 

The port uses standard 2.54mm pitch header pins, and you can connect to them using Dupont connectors.

Even though the serial output port provides **+5V**, **GND**, **TX** and **RX** pins, you really only need to connect to the **TX** pin and set the serial baud rate to **115200**.

# Known Issues

## Mouse Compatibility

Some mice do not immediately work on the Commodore CDTV when it is first powered on. When first powered on, the Commodore CDTV gets into a mode where it will only work with the mouse signals coming from a CDTV remote controller. If you have a mouse plugged in to Port 1 then this mouse and the remote control mouse will not work and will clash with each other.

### Workaround

* Option 1: Press **LEFT** or **RIGTH** mouse button on the external mouse, then press the **A** or **B** button on the CDTV remote controller.

* Option 2: Use the CDTV remote controller to switch to **Joystick mode**, then back to **Mouse mode**. This seems to then allow for the mouse in Port 1 to start working, and will continue to work, even the CDTV restarts/reboots again (as long as it does not completely lose power.

Certain mice seem to work immediately without having to apply the workaround.

# Technical Support

If you have any issues with the initial setup and use of this RGBtoHDMI board then please raise a ticket at:

https://github.com/solarmon/RGBtoHDMI-CDTV-v2/issues

