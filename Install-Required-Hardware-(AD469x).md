<!--  
## Install Required Hardware (AD469x)  
-->  

# Table of Contents

1. [Configuration for local IIO Oscilloscope access](#configuration-for-local-iio-oscilloscope-access)
2. [Configuration for remote IIO Oscilloscope access via ethernet](#configuration-for-remote-iio-oscilloscope-access-via-ethernet)



## Configuration for local IIO Oscilloscope access
<br><br>
The DataStorm DAQ development kit is designed to run as a standalone desktop computer. Connect a keyboard, mouse and HDMI display to operate in this mode.
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad469x/ad469x_platform_Int_digilent_2.png" width="1000"/>

The AD469x demonstration uses AD4696&reg; Evaluation Platform in this configuration which is comprised of the following components:
* Analog Devices [EV-AD4696-FMCZ] (also known as EVAL-AD4696-FMCZ) data converter board
* DataStorm DAQ (Trenz Intel&reg; Cyclone&reg; V SoC [TEI0022 Development Board] ) (includes 12VDC power supply) 
* Digilent&reg; [Analog Discovery 2] Signal Generator with dual outputs 
* Digilent [Discovery BNC adapter board]
* One (1) [BNC Male to SMB Female] Cable
* Monitor with HDMI input
* HDMI cable
* Keyboard and Mouse with USB connectors
* Separate Windows PC running Digilent WaveForms App

### Assemble the Hardware

Follow the steps in the order shown below.

1. Insert the Micro SD card into the SD card slot
2. Insert the EVAL-AD469x-FMCZ FMC connector into the FMC mating connector on the DataStorm DAQ board
3. Attach the monitor to the DataStorm DAQ using an HDMI cable
4. Attach the keyboard and mouse to the DataStorm DAQ using any of the 4 USB ports
5. Connect the Signal Generator to the EVAL-AD469x-FMCZ SMA connectors
6. Ensure that Jumper JP11 is at position B to give onboard 5V reference, Jumper JP8 is in position A to give VADJ from FMC connector, Jumper JP7 is in position A to supply LDOin with AVDD.
7. Connect the power supply to the DataStorm DAQ
8. Plug the AC-DC adapter into an AC outlet



## Configuration for remote IIO Oscilloscope access via ethernet

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad469x/ad469x_platform_Ext_digilent_2.png" width="1000"/>

The AD469x demonstration uses AD4696&reg; Evaluation Platform in this configuration which is comprised of the following components:

* Analog Devices [EV-AD4696-FMCZ] (also known as EVAL-AD4696-FMCZ) data converter board
* DataStorm DAQ (Trenz Intel Cyclone V SoC [TEI0022 Development Board]) (includes 12VDC power supply)
* Host Windows PC with IIO Oscilloscope and Digilent WaveForms App installed
* Ethernet Cable
* Micro USB cable
* Digilent [Analog Discovery 2] Signal Generator with dual outputs 
* Digilent [Discovery BNC adapter board]
* one (1) [BNC male to SMB Female] Cable


### Assemble the Hardware

Follow the steps in the order shown below.
1. Insert the Micro SD card into the SD card slot
2. Insert the EVAL-AD469x-FMCZ FMC connector into the FMC mating connector on the DataStorm DAQ board
3. Attach PC via ethernet cable
4. Attach the Micro USB cable
5. Connect the Signal Generator to the EVAL-AD469x-FMCZ SMA connectors (channel 0)
6. Ensure that Jumper JP11 is at position B to give onboard 5V reference, Jumper JP8 is in position A to give VADJ from FMC connector, Jumper JP7 is in position A to supply LDOin with AVDD.
7. Connect the power supply to the DataStorm DAQ
8. Plug the AC-DC adapter into an AC outlet



<!--
* #### Connect the microUSB cable (#X) between the J600 ___CONSOLE___  and a PC.
-->
  
<br><br> 
  
***

__[Next- Install Required Software](https://github.com/ArrowElectronics/data-storm-daq/wiki/Install-Required-Software-(AD469x))__
<br>  
__[Return to AD469x Quick Start Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD469x-Platform-Quick-Start-Guide)__

[EVAL-AD469x-FMCZ]: <https://www.arrow.com/en/products/eval-ad4696fmcz/analog-devices>
[TEI0022 Development Board]: <https://www.arrow.com/en/products/datastormdaq/trenz-electronic-gmbh>  


[BNC male to SMB Female]: <https://www.amazon.com/DHT-Electronics-coaxial-assembly-female/dp/B00CSBL4PY/ref=sr_1_6?dchild=1&keywords=bnc+male+to+smb+female&qid=1630694557&sr=8-6>
[Digilent WaveForms]: <https://digilent.com/shop/software/digilent-waveforms/>
[Analog Discovery 2]: <https://digilent.com/shop/analog-discovery-2-100ms-s-usb-oscilloscope-logic-analyzer-and-variable-power-supply/>
[Discovery BNC adapter board]: <https://digilent.com/shop/bnc-adapter-for-analog-discovery/>
[EVAL-AD469x-FMCZ]: https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/eval-ad4696.html
[EV-AD4696-FMCZ]: https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/eval-ad4696.html
