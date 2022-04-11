The DataStorm DAQ development kit is designed to run as a standalone desktop computer. Connect a keyboard, mouse and HDMI display to operate in this mode.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/data_storm_daq_platform_Int_digilent_2.png" width="1000" hspace="20"/>

The following components are needed to Boot the DataStorm DAQ:
* Analog Devices [EVAL-AD400x-FMCZ] data converter board
* Trenz Intel&reg; Cyclone&reg; V SoC [TEI0022 Development Board] (includes 12VDC power supply)
* Signal Generator with dual outputs capable of channel tracking and inversion for differential outputs
* Two (2) [BNC to SMA] Cables 
* Monitor with HDMI input
* HDMI cable
* Keyboard and Mouse with USB connectors
* Micro SD card

### Configure BOOTSEL DIP Switches

Select the SD card as the boot source for the processor.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/bootsel_sw.png" width="600" hspace="40"/><br>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/datastorm_daq_bootsel.png" width="400" hspace="40"/><br>

### Configure FMC_VADJ DIP Switches

The FMC_VADJ power rails provide power to the EVAL-ADRV9002NP/W1/PCBZ via the FMC interface. This is an adjustable voltage. It must be set to 3.3V. Modify the VID_SW DIP switch settings to select 3.3V.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/vid_sw_3p3.png" width="700" hspace="40"/>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/datastorm_daq_vid_3p3.png" width="400" hspace="40"/>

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

<br><br>  
#### [Next - Run the Demonstration](Run-the-Demonstration)

#### [ Return to - Update the Bootable SD Card image](https://github.com/ArrowElectronics/data-storm-daq/wiki/Update-the-Bootable-SD-Card-image)  
#### [ Return to - Add FMC interface support to the GSRD](https://github.com/ArrowElectronics/data-storm-daq/wiki/Add-FMC-interface-support-to-the-GSRD)  

[TEI0022 Development Board]: <https://www.arrow.com/en/products/datastormdaq/trenz-electronic-gmbh>