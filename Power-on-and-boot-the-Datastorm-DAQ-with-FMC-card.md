The DataStorm DAQ development kit is designed to run as a standalone desktop computer. Connect a keyboard, mouse and HDMI display to operate in this mode.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/data_storm_daq_platform_Int.png" width="1000" hspace="20"/>

The following components are needed to Boot the DataStorm DAQ:
* Analog Devices [EVAL-AD400x-FMCZ] data converter board
* Trenz Intel&reg; Cyclone&reg; V SoC [TEI0022 Development Board] (includes 12VDC power supply)
* Signal Generator with dual outputs capable of channel tracking and inversion for differential outputs
* Two (2) [BNC to SMA] Cables 
* Monitor with HDMI input
* HDMI cable
* Keyboard and Mouse with USB connectors
* Micro SD card


### Assemble the Hardware

Follow the steps in the order shown below.

1. Insert the EVAL-AD400x-FMCZ FMC connector into the FMC mating connector on the Trenz TEI0022 board
1. Insert the Micro SD card into the SD card slot.
1. Attach the monitor to the TEI0022 using an HDMI cable
1. Attach the keyboard and mouse to the TEI0022 using any of the 4 USB ports
3. Connect the Signal Generator to the EVAL-AD400x-FMCZ SMA connectors
1. Connect the power supply to the TEI0022
1. Plug the AC-DC adapter into an AC outlet

Wait approximately 30 seconds for the DataStorm DAQ to boot.

The default desktop will appear on the HDMI display. The IIO Oscilloscope application will be automatically launched. 

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/desktop.png" width="800" hspace="40"/>

### Shutting down the demo

* Power down the target. Launch a Root Terminal. Type the following  
  
        $ poweroff  

* Wait 30 seconds and then you can safely power down the DataStorm DAQ

<br><br>  
#### [Next - Run the Demonstration](Run-the-Demonstration)

#### [ Return to - Update the Bootable SD Card image](https://github.com/ArrowElectronics/data-storm-daq/wiki/Update-the-Bootable-SD-Card-image)  
#### [ Return to - Add an FMC Card to the GSRD](https://github.com/ArrowElectronics/data-storm-daq/wiki/Add-an-FMC-Card-to-the-GSRD)  

[TEI0022 Development Board]: <https://www.arrow.com/en/products/datastormdaq/trenz-electronic-gmbh>