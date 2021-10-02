In addition to the DataStorm DAQ development kit running either  in standalone mode or remotely via Ethernet cable, it can also run for no-OS software while connected to computer via an usb cable.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad7768-1/ad7768-1_platform_noOS_digilent.png" width="1000" hspace="40"/>

### Configuration for no-OS software access
The AD7768-1 Evaluation Platform in this configuration is comprised of the following components:
* Analog Devices [EV-AD7768-1FMCZ] (also Known As EVAL-AD7768-1) data converter board
* DataStorm DAQ (Trenz Intel&reg; Cyclone&reg; V SoC [TEI0022 Development Board](https://www.arrow.com/en/products/datastormdaq/trenz-electronic-gmbh))(includes 12VDC power supply) 
* Digilent [Analog Discovery 2] Signal Generator with dual outputs 
* Digilent [Discovery BNC adapter board]
* Two (2) [BNC male to SMB Female] Cables
* USB connectors

### Configure BOOTSEL DIP Switches

Select the SD card as the boot source for the processor.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/bootsel_sw.png" width="600" hspace="40"/><br>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/datastorm_daq_bootsel.png" width="400" hspace="40"/><br>

### Configure FMC_VADJ DIP Switches

The FMC_VADJ power rails provide power to the EV-AD7768-1FMCZ via the FMC interface. This is an adjustable voltage. It must be set to 3.3V. Modify the VID_SW DIP switch settings to select 3.3V.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/vid_sw_3p3.png" width="700" hspace="40"/>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/datastorm_daq_vid_3p3.png" width="400" hspace="40"/>

### Assemble the Hardware

Follow the steps in the order shown below.

* Insert the Micro SD card into the SD card slot
* Insert the EV-AD7768-1FMCZ FMC connector into the FMC mating connector on the Trenz DataStorm DAQ board
* Connect the Signal Generator to the EV-AD7768-1FMCZ SMA connectors
* Ensure that Jumper VINSEL is in position B EV-AD7768-1FMCZ board, for it to be powered via the FMC connector

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad7768-1/power_source_jumpers.png" hspace="20" width="300" />

* Connect the power supply to the DataStorm DAQ
* Plug the AC-DC adapter into an AC outlet

## Signal Source

The AD7768-1 requires a Differential signal from a signal source. AD7768-1 accepts input voltage from AVSS to AVDD1 centered around VCM=(AVDD1-AVSS)/2, and differential input full swing equal to Vref, above which  ADC conversion will saturate. The AD7768-1, in its default configuration, is setup with Vref equal to 4.096V, VDD equal to 5V & VSS equal to GND. VSS can be changes to -2.5V from onboard GAVSSA or through external supply. So by default AD7768-1 requires the input signal to be centered around VCM equal to 2.5V which can be externally given through VCM input on AD7768-1-FMCZ. Connect the Differential signal source to VIN+ and VIN- input of AD7768-1. Give external noise free variable VCM supply to VCM input & adjust it in range 2V to 3.5V for better output. A single ended signal generator with 2 outputs can be used to generate the differential signals driving the AD7768-1 inputs. 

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

 However, the EV-AD7768-1FMCZ board is set up to use the ADA4807 buffers which offset the inputs by __VCOM__. __VCOM__ starts out as an output __(VCM_OUT)__ from the AD7768-1 at (AVDD1-AVSS)/2 and goes through select jumpers (0 ohm resistors) VCM, and unity gain voltage follower as seen below. This means that the user is expected to provide a true differential input centered at AVSS, and the VCOM takes care of shifting it up.

By default, VCM is set to position A.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad7768-1/ad7768-1_vcom.png" hspace="40" width="800" />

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

***

__[Return to AD7768-1 Quick Start Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7768‐1-Platform-Quick-Start-Guide)__

<br>

[EV-AD7768-1FMCZ]: <https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/EVAL-AD7768-1.html#eb-overview>
[TEI0022 Development Board]: <https://www.arrow.com/en/products/datastormdaq/trenz-electronic-gmbh>

[BNC male to SMB Female]: <https://www.amazon.com/DHT-Electronics-coaxial-assembly-female/dp/B00CSBL4PY/ref=sr_1_6?dchild=1&keywords=bnc+male+to+smb+female&qid=1630694557&sr=8-6>
[Digilent WaveForms]: <https://digilent.com/shop/software/digilent-waveforms/>
[Analog Discovery 2]: <https://digilent.com/shop/analog-discovery-2-100ms-s-usb-oscilloscope-logic-analyzer-and-variable-power-supply/>
[Discovery BNC adapter board]: <https://digilent.com/shop/bnc-adapter-for-analog-discovery/>


