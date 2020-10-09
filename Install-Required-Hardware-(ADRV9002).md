## Install Required Hardware (ADRV9002)

# Table of Contents

1. [Configuration for local IIO Oscilloscope access](#configuration-for-local-iio-oscilloscope-access)
2. [Configuration for remote IIO Oscilloscope access via ethernet](#configuration-for-remote-iio-oscilloscope-access-via-ethernet)



## Configuration for local IIO Oscilloscope access
<br><br>

The DataStorm DAQ development kit is designed to run as a standalone desktop computer. Connect a keyboard, mouse and HDMI display to operate in this mode.
<br>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/adrv9002/adrv9002_platform_complete.png" width="1000" hspace="40"/>

The ADRV9002 Evaluation Platform in this configuration is comprised of the following components:
* Analog Devices [EVAL-ADRV9002NP/W1/PCBZ] data converter board
* Trenz Intel&reg; Cyclone&reg; V SoC [TEI0022 Development Board] (includes 12VDC power supply) 
* Signal Generator for input signal
* Optional Signal Generator for Reference Clock
* Signal Analyzer
* Two (2) [BNC to SMA] Cables
* Monitor with HDMI input
* HDMI cable
* Keyboard and Mouse with USB connectors


### Assemble the Hardware

Follow the steps in the order shown below.

1. Insert the EVAL-ADRV9002NP/W1/PCBZ FMC connector into the FMC mating connector on the Trenz TEI0022 board
2. Attach the monitor to the TEI0022 using an HDMI cable
3. Attach the keyboard and mouse to the TEI0022 using any of the 4 USB ports
3. Connect the Signal Generator to the EVAL-ADRV9002NP/W1/PCBZ SMA connectors
4. Connect the power supply to the TEI0022
5. Plug the AC-DC adapter into an AC outlet



## Configuration for remote IIO Oscilloscope access via ethernet

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/adrv9002/adrv9002_platform_ext.png" width="1000" hspace="40"/>

The ADRV9002 Evaluation Platform in this configuration is comprised of the following components:
* Analog Devices [EVAL-ADRV9002NP/W1/PCBZ] data converter board
* Trenz Intel&reg; Cyclone&reg; V SoC [TEI0022 Development Board] (includes 12VDC power supply) 
* Signal Generator for input signal
* Optional Signal Generator for Reference Clock
* Signal Analyzer
* Two (2) [BNC to SMA] Cables
* Computer with IIO Oscilloscope installed
* Ethernet Cable
* Micro USB cable

### Assemble the Hardware

Follow the steps in the order shown below.

1. Insert the EVAL-ADRV9002NP/W1/PCBZ FMC connector into the FMC mating connector on the Trenz TEI0022 board
2. Attach PC via ethernet cable
3. Attach the Micro USB cable
3. Connect the Signal Generator to the EVAL-ADRV9002NP/W1/PCBZ SMA connectors
4. Connect the power supply to the TEI0022
5. Plug the AC-DC adapter into an AC outlet

<br>
 
__[Next- Install Required Software](https://github.com/ArrowElectronics/data-storm-daq/wiki/Install-Required-Software-(ADRV9002))__
<br>  
__[Return to ADRV9002 Quick Start Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/ADRV9002-Platform-Quick-Start-Guide)__

[EVAL-ADRV9002NP/W1/PCBZ]: <https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/eval-adrv9002.html#eb-overview>
[TEI0022 Development Board]: <https://github.com/ArrowElectronics/data-storm-daq/wiki/Developr-Resources>

[BNC to SMA]: <https://www.arrow.com/en/products/245101-04-m0.50/amphenol-rf>




