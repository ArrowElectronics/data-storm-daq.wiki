<!--  
## Install Required Hardware (AD738x)  
-->  

# Table of Contents

1. [Configuration for local IIO Oscilloscope access](#configuration-for-local-iio-oscilloscope-access)
2. [Configuration for remote IIO Oscilloscope access via ethernet](#configuration-for-remote-iio-oscilloscope-access-via-ethernet)



## Configuration for local IIO Oscilloscope access
<br><br>
The DataStorm DAQ development kit is designed to run as a standalone desktop computer. Connect a keyboard, mouse and HDMI display to operate in this mode.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad7606b/ad7606b_platform_int.png" width="1000" hspace="40"/>

The AD738x Evaluation Platform in this configuration is comprised of the following components:
* Analog Devices [EVAL-AD738x-FMCZ] data converter board
* DataStorm DAQ (Trenz Intel&reg; Cyclone&reg; V SoC [TEI0022 Development Board]) (includes 12VDC power supply) 
* Signal Generator with dual outputs capable of channel tracking and inversion for differential outputs
* one (1) [BNC to SMA] Cables
* Monitor with HDMI input
* HDMI cable
* Keyboard and Mouse with USB connectors


### Assemble the Hardware

Follow the steps in the order shown below.

1. Insert the EVAL-AD738x-FMCZ FMC connector into the FMC mating connector on the DataStorm DAQ board
2. Attach the monitor to the DataStorm DAQ using an HDMI cable
3. Attach the keyboard and mouse to the DataStorm DAQ using any of the 4 USB ports
3. Connect the Signal Generator to the EVAL-AD738x-FMCZ SMA connectors
4. Connect the power supply to the DataStorm DAQ
5. Plug the AC-DC adapter into an AC outlet



## Configuration for remote IIO Oscilloscope access via ethernet

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad7606b/ad7606b_platform_Ext.png" width="1000" hspace="40"/>

The AD738x&reg; Evaluation Platform in this configuration is comprised of the following components:
The AD738x Evaluation Platform in this configuration is comprised of the following components:
* Analog Devices [EVAL-AD738x-FMCZ] data converter board
* DataStorm DAQ (Trenz Intel Cyclone V SoC [TEI0022 Development Board]) (includes 12VDC power supply)
* Computer with IIO Oscilloscope installed
* Ethernet Cable
* Micro USB cable
* Signal Generator with dual outputs capable of channel tracking and inversion for differential outputs
* one (1) [BNC to SMA] Cables


### Assemble the Hardware

Follow the steps in the order shown below.
1. Insert the EVAL-AD738x-FMCZ FMC connector into the FMC mating connector on the DataStorm DAQ board
2. Attach PC via ethernet cable
3. Attach the Micro USB cable to the micro-USB connector for UART access
4. Connect the Signal Generator to the EVAL-AD738x-FMCZ SMA connectors
5. Connect the power supply to the DataStorm DAQ
6. Plug the AC-DC adapter into an AC outlet


<!--
* #### Connect the microUSB cable (#X) between the J600 ___CONSOLE___  and a PC.
-->
  
<br><br> 
  
***

__[Next- Install Required Software](https://github.com/ArrowElectronics/data-storm-daq/wiki/Install-Required-Software-(AD738x))__
<br>  
__[Return to AD738x Quick Start Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD738x-Platform-Quick-Start-Guide)__

[EVAL-AD738x-FMCZ]: <https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/EVAL-AD738xFMCZ.html>
[TEI0022 Development Board]: <https://www.arrow.com/en/products/datastormdaq/trenz-electronic-gmbh>  


[BNC to SMA]: <https://www.arrow.com/en/products/245101-04-m0.50/amphenol-rf>


