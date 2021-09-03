In addition to the DataStorm DAQ development kit running either  in standalone mode or remotely via Ethernet cable, it can also run for no-OS software while connected to computer via an usb cable.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad7606b/ad7606b_platform_noOS_digilent.png" width="1000" hspace="40"/>

### Configuration for no-OS software access
The AD7606B Evaluation Platform in this configuration is comprised of the following components:
* Analog Devices [EVAL-AD7606B-FMCZ] data converter board
* DataStorm DAQ (Trenz Intel&reg; Cyclone&reg; V SoC [TEI0022 Development Board](https://www.arrow.com/en/products/datastormdaq/trenz-electronic-gmbh))(includes 12VDC power supply) 
* Digilent [Analog Discovery 2] Signal Generator with dual outputs 
* Digilent [Discovery BNC adapter board]
* One (1) [BNC Male to SMB Female] Cable
* USB connectors

### Configure BOOTSEL DIP Switches

Select the SD card as the boot source for the processor.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/bootsel_sw.png" width="600" hspace="40"/><br>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/datastorm_daq_bootsel.png" width="400" hspace="40"/><br>

### Configure FMC_VADJ DIP Switches

The FMC_VADJ power rails provide power to the EVAL-AD7606B-FMCZ via the FMC interface. This is an adjustable voltage. It must be set to 3.3V. Modify the VID_SW DIP switch settings to select 3.3V.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/vid_sw_3p3.png" width="700" hspace="40"/>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/datastorm_daq_vid_3p3.png" width="400" hspace="40"/>

### Assemble the Hardware

Follow the steps in the order shown below.

* Insert the Micro SD card into the SD card slot
* Insert the EVAL-AD7606B-FMCZ FMC connector into the FMC mating connector on the DataStorm DAQ board
* Attach the monitor to the DataStorm DAQ using an HDMI cable
* Attach the keyboard and mouse to the DataStorm DAQ using any of the 4 USB ports
* Connect the Signal Generator to the EVAL-AD7606B-FMCZ SMA connectors
* Ensure that Jumper JP5 is removed, Jumper JP1 is in position A to remove standby, Jumper JP6 is in position B to get internal voltage reference on AD7606B and Jumper JP2 is in position A to get +12V from FMC on the EVAL-AD7606B-FMCZ board, for it to be powered via the FMC connector.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad7606b/source_jumpers.PNG" hspace="20" width="300" />
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad7606b/source_jumpers_1.PNG" hspace="20" width="350" />

* Connect the power supply to the DataStorm DAQ
* Plug the AC-DC adapter into an AC outlet

## Signal Source

A signal generator is used to generate the single ended or bipolar signal, driving the AD7606B inputs. The AD7606B expects the input signals to swing between AGND and +/-AVCC. This means that the user is expected to provide a single ended bipolar input signal with max amplitude within +AVCC to -AVCC respected to AGND.

Install (if not already done) the [Digilent WaveForms] App.

Open the __WaveForms__ App and Click on __Wavegen__ in the left margin which opens a waveform widow

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/data_storm_daq_wavegen.png" width="700" hspace="30"/>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_1.png" valign="middle" /> Click on __Channels__ and select 2   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_2.png" valign="middle" /> Select __Type__ as Sine   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_3.png" valign="middle" /> Select __Frequency__ or __Period__  
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_4.png" valign="middle" /> Set __Amplitude__ to 2V   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_5.png" valign="middle" /> Set __Offset__ (Common Mode Voltage) to 2.5V   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_6.png" valign="middle" /> For Channel 2, Match the Channel 1 settings   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_7.png" valign="middle" /> Select the __Phase__ to 180 degrees for Inverse signal   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_8.png" valign="middle" /> Click __Run All__


### Software for no-OS access 

There are a few software components that need to be installed in order to run this demo successfully:

1. A SW terminal like [Tera Term VT](https://osdn.net/projects/ttssh2/releases/)  or [Putty](https://www.putty.org/) 

### Connect to the target terminal

* A wired Micro USB serial port connection between the host PC and the embedded target is required
* Launch a linux terminal (like _Tera Term VT_ or _Putty_) and connect using __serial port__
* Select __115200__ baud
* __[Select the appropriate target COM port](https://superuser.com/questions/1059447/how-to-check-com-ports-in-windows-10)__


## Run the demonstration standalone for no‐OS (AD7606B)
Power up the unit using [this](https://github.com/ArrowElectronics/data-storm-daq/wiki/Run-the-no-OS-Demonstration-Standalone-(AD7606B)#configuration-for-no-OS-software-access) hardware configuration.

Application will be automatically run on the system boot up. No configuration is required.

**Serial Interface**

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad7606b/ad7606b_no-OS_serial_output.png" width="800"/><br>

**Parallel Interface**

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad7606b/ad7606b_no-OS_parallel_output.png" width="800"/><br>

***

__[Return to AD7606B Quick Start Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7606B-Platform-Quick-Start-Guide)__

<br>

[EVAL-AD7606B-FMCZ]: <https://www.arrow.com/en/products/eval-ad7606bfmcz/analog-devices>
[TEI0022 Development Board]: <https://www.arrow.com/en/products/datastormdaq/trenz-electronic-gmbh>

[BNC male to SMB Female]: <https://www.amazon.com/DHT-Electronics-coaxial-assembly-female/dp/B00CSBL4PY/ref=sr_1_6?dchild=1&keywords=bnc+male+to+smb+female&qid=1630694557&sr=8-6>
[Digilent WaveForms]: <https://digilent.com/shop/software/digilent-waveforms/>
[Analog Discovery 2]: <https://digilent.com/shop/analog-discovery-2-100ms-s-usb-oscilloscope-logic-analyzer-and-variable-power-supply/>
[Discovery BNC adapter board]: <https://digilent.com/shop/bnc-adapter-for-analog-discovery/>


