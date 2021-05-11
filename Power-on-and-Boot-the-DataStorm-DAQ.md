The DataStorm DAQ development kit is designed to run as a standalone desktop computer. Connect a keyboard, mouse and HDMI display to operate in this mode.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dsd_standalone.png" width="700" hspace="40"/>

The following components are needed to Boot the DataStorm DAQ:
* Trenz Intel&reg; Cyclone&reg; V SoC [TEI0022 Development Board] (includes 12VDC power supply) 
* Monitor with HDMI input
* HDMI cable
* Keyboard and Mouse with USB connectors
* Micro SD card

### Configure BOOTSEL DIP Switches

Select the SD card as the boot source for the processor.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/bootsel_sw.png" width="600" hspace="40"/><br>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/datastorm_daq_bootsel.png" width="400" hspace="40"/><br>

### Configure FMC_VADJ DIP Switches

### Assemble the Hardware

Follow the steps in the order shown below.

1. Insert the Micro SD card into the SD card slot.
1. Attach the monitor to the TEI0022 using an HDMI cable
1. Attach the keyboard and mouse to the TEI0022 using any of the 4 USB ports
1. Connect the power supply to the TEI0022
1. Plug the AC-DC adapter into an AC outlet

Wait approximately 30 seconds for the DataStorm DAQ to boot.

The default desktop will appear on the HDMI display. The IIO Oscilloscope application will be automatically launched. Close both IIO Oscilloscope windows.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/desktop.png" width="800" hspace="40"/>

<br><br>


**[Next - Modify the LEDs](https://github.com/ArrowElectronics/data-storm-daq/wiki/modify-the-fpga-leds-from-the-linux-prompt)**  

**[Return - GSRD](https://github.com/ArrowElectronics/data-storm-daq/wiki/Golden-System-Reference-Design-(GSRD))**

[TEI0022 Development Board]: <https://www.arrow.com/en/products/datastormdaq/trenz-electronic-gmbh>