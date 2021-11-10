<!--  
## Install Required Hardware (AD738x)  
-->  

# Table of Contents

1. [Configuration for local IIO Oscilloscope access](#configuration-for-local-iio-oscilloscope-access)
2. [Configuration for remote IIO Oscilloscope access via ethernet](#configuration-for-remote-iio-oscilloscope-access-via-ethernet)



## Configuration for local IIO Oscilloscope access
<br><br>
The DataStorm DAQ development kit is designed to run as a standalone desktop computer. Connect a keyboard, mouse and HDMI display to operate in this mode.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad738x/ad738x_platform_Int_digilent_2.png" width="1100"/>

The AD738x demonstration uses AD7380® or AD7381® Evaluation Platform in this configuration which is comprised of the following components:
* Analog Devices [EVAL-AD7380-FMCZ] or [EVAL-AD7381-FMCZ] data converter board
* DataStorm DAQ (Trenz Intel&reg; Cyclone&reg; V SoC [TEI0022 Development Board] ) (includes 12VDC power supply) 
* Digilent [Analog Discovery 2] Signal Generator with dual outputs 
* Digilent [Discovery BNC adapter board]
* Two (2) [BNC male to SMB Female] Cables
* Monitor with HDMI input
* HDMI cable
* Keyboard and Mouse with USB connectors
* Separate Windows PC running Digilent WaveForms App


### Assemble the Hardware

Follow the steps in the order shown below.

1. Insert the EVAL-AD738x-FMCZ FMC connector into the FMC mating connector on the DataStorm DAQ board
2. Attach the monitor to the DataStorm DAQ using an HDMI cable
3. Attach the keyboard and mouse to the DataStorm DAQ using any of the 4 USB ports
3. Connect the Signal Generator to the EVAL-AD738x-FMCZ SMA connectors
4. Ensure that Jumper LK4 is on position 3,4 for setting external reference to +3.3V, Jumper LK3 is in position 1,2 to to get +12V from FMC on the EVAL-AD738x-FMCZ board, Jumper LK5 is in position 3,4 to get onboard vlogic supply on AD738x. Ensure Jumper LK1 & LK2 is in position 1,2.
5. Connect the power supply to the DataStorm DAQ
6. Plug the AC-DC adapter into an AC outlet



## Configuration for remote IIO Oscilloscope access via ethernet

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad738x/ad738x_platform_Ext_digilent_2.png" width="900"/>

The AD738x demonstration uses AD7380&reg; or AD7381&reg; Evaluation Platform in this configuration which is comprised of the following components:

* Analog Devices [EVAL-AD7380-FMCZ] or [EVAL-AD7381-FMCZ] data converter board
* DataStorm DAQ (Trenz Intel Cyclone V SoC [TEI0022 Development Board]) (includes 12VDC power supply)
* Host Windows PC with IIO Oscilloscope and Digilent WaveForms App installed
* Ethernet Cable
* Micro USB cable
* Digilent [Analog Discovery 2] Signal Generator with dual outputs 
* Digilent [Discovery BNC adapter board]
* Two (2) [BNC male to SMB Female] Cable


### Assemble the Hardware

Follow the steps in the order shown below.
1. Insert the EVAL-AD738x-FMCZ FMC connector into the FMC mating connector on the DataStorm DAQ board
2. Attach PC via ethernet cable
3. Attach the Micro USB cable to the micro-USB connector for UART access
4. Connect the Signal Generator to the EVAL-AD738x-FMCZ SMA connectors
5. Ensure that Jumper LK4 is on position 3,4 for setting external reference to +3.3V, Jumper LK3 is in position 1,2 to to get +12V from FMC on the EVAL-AD738x-FMCZ board, Jumper LK5 is in position 3,4 to get onboard vlogic supply on AD738x. Ensure Jumper LK1 & LK2 is in position 1,2.
6. Connect the power supply to the DataStorm DAQ
7. Plug the AC-DC adapter into an AC outlet


<!--
* #### Connect the microUSB cable (#X) between the J600 ___CONSOLE___  and a PC.
-->
  
<br><br> 
  
***

__[Next- Install Required Software](https://github.com/ArrowElectronics/data-storm-daq/wiki/Install-Required-Software-(AD738x))__
<br>  
__[Return to AD738x Quick Start Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD738x-Platform-Quick-Start-Guide)__

[EVAL-AD738x-FMCZ]: <https://www.arrow.com/en/products/search?cat=&q=eval-ad738&r=true>
[TEI0022 Development Board]: <https://www.arrow.com/en/products/datastormdaq/trenz-electronic-gmbh>  


[BNC male to SMB Female]: <https://www.amazon.com/DHT-Electronics-coaxial-assembly-female/dp/B00CSBL4PY/ref=sr_1_6?dchild=1&keywords=bnc+male+to+smb+female&qid=1630694557&sr=8-6>
[Digilent WaveForms]: <https://digilent.com/shop/software/digilent-waveforms/>
[Analog Discovery 2]: <https://digilent.com/shop/analog-discovery-2-100ms-s-usb-oscilloscope-logic-analyzer-and-variable-power-supply/>
[Discovery BNC adapter board]: <https://digilent.com/shop/bnc-adapter-for-analog-discovery/>
[EVAL-AD7380-FMCZ]: <https://www.arrow.com/en/products/eval-ad7380fmcz/analog-devices>
[EVAL-AD7381-FMCZ]: <https://www.arrow.com/en/products/eval-ad7381fmcz/analog-devices>
