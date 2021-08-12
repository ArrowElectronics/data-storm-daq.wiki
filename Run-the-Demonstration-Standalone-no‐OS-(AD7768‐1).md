In addition to the DataStorm DAQ development kit running either  in standalone mode or remotely via Ethernet cable, it can also run for no-OS software while connected to computer via an usb cable.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad7768-1/data_storm_daq_platform_NOOS.png" width="1000" hspace="40"/>

### Configuration for no-OS software access
The AD7768-1 Evaluation Platform in this configuration is comprised of the following components:
* Analog Devices [EVAL-AD7768-1-FMCZ] data converter board
* Trenz Intel&reg; Cyclone&reg; V SoC [TEI0022 Development Board](https://www.arrow.com/en/products/datastormdaq/trenz-electronic-gmbh)(includes 12VDC power supply) 
* Signal Generator with dual outputs capable of channel tracking and inversion for differential outputs
* Two (2) [BNC to SMA] Cables
* USB connectors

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

* Insert the Micro SD card into the SD card slot
* Insert the EVAL-AD7768-1-FMCZ FMC connector into the FMC mating connector on the Trenz TEI0022 board
* Connect the Signal Generator to the EVAL-AD7768-1-FMCZ SMA connectors
* Ensure that Jumper VINSEL is in position B EVAL-AD7768-1 board, for it to be powered via the FMC connector

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad7768-1/power_source_jumpers.png" hspace="20" width="300" />

* Connect the power supply to the TEI0022
* Plug the AC-DC adapter into an AC outlet
## Signal Source

A signal generator with 2 outputs is used to generate the differential signals driving the AD7768-1 inputs. The AD7768-1 expects the input signals to swing between AVSS and AVDD1. This means that the user is expected to provide a true differential input centered at VCOM (AVDD1-AVSS)/2.

* Set up the first channel to generate the desired signal
* Set up the second channel for tracking the first channel
* Offset both channels with VCOM.

### Software for no-OS access 

There are a few software components that need to be installed in order to run this demo successfully:

1. A SW terminal like [Tera Term VT](https://osdn.net/projects/ttssh2/releases/)  or [Putty](https://www.putty.org/) 

### Connect to the target terminal

* A wired Micro USB serial port connection between the host PC and the embedded target is required
* Launch a linux terminal (like _Tera Term VT_ or _Putty_) and connect using __serial port__
* Select __115200__ baud
* __[Select the appropriate target COM port](https://superuser.com/questions/1059447/how-to-check-com-ports-in-windows-10)__


## Run the demonstration standalone for no‐OS (AD7768‐1)
Power up the unit using [this](https://github.com/ArrowElectronics/data-storm-daq/wiki/Run-the-Demonstration-Standalone-NO%E2%80%90OS-(AD7768%E2%80%901)#configuration-for-no-OS-software-access) hardware configuration.

Application will be automatically run on the system boot up. No configuration is required.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad7768-1/ad7768-1_adcdata_noos.png" width="900" hspace="40"/><br>

__[Return to AD7768-1 Quick Start Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7768‐1-Platform-Quick-Start-Guide)__

<br>

[EVAL-AD7768-1-FMCZ]: <https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/EVAL-AD7768-1.html#eb-overview>
[TEI0022 Development Board]: <https://www.arrow.com/en/products/datastormdaq/trenz-electronic-gmbh>

[BNC to SMA]: <https://www.arrow.com/en/products/245101-04-m0.50/amphenol-rf>


