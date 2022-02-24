In addition to the DataStorm DAQ development kit running either in standalone hardware configuration or remote configuration via an Ethernet cable, it can also run no-OS baremetal software while being connected to a PC via a USB cable.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad463x/ad463x_qsg_no-os.png" width="1000"/>

### Configuration for no-OS software access
The AD463x demonstration uses AD4630-24® Evaluation Platform in this configuration which is comprised of the following components:
* Analog Devices [EVAL-AD4630-24] (also known as EVAL-AD4630-24-FMCZ) data converter board
* DataStorm DAQ (Trenz Intel&reg; Cyclone&reg; V SoC [TEI0022 Development Board](https://www.arrow.com/en/products/datastormdaq/trenz-electronic-gmbh)) (includes 12VDC power supply) 
* Digilent [Analog Discovery 2] Signal Generator with dual outputs 
* Digilent [Discovery BNC adapter board]
* One (1) [BNC Male to SMB Female] Cable
* USB connectors
* Separate Windows PC running Digilent WaveForms App and Terminal Program

### Configure BOOTSEL DIP Switches

Select the SD card as the boot source for the processor.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/bootsel_sw.png" width="600" hspace="40"/><br>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/datastorm_daq_bootsel.png" width="400" hspace="40"/><br>

### Configure FMC_VADJ DIP Switches

The FMC_VADJ power rails provide power to the EVAL-AD4630-24-FMCZ via the FMC interface. This is an adjustable voltage. It must be set to 3.3V. Modify the VID_SW DIP switch settings to select 3.3V.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/vid_sw_3p3.png" width="700" hspace="40"/>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/datastorm_daq_vid_3p3.png" width="400" hspace="40"/>

### Assemble the Hardware

Follow the steps in the order shown below.

* Insert the Micro SD card into the SD card slot
* Insert the EVAL-AD4630-24-FMCZ FMC connector into the FMC mating connector on the DataStorm DAQ board
* Connect the Micro USB cable between the serial port of the DataStorm DAQ board and the host PC.
* Connect the Signal Generator to the EVAL-AD4630-24-FMCZ SMA connectors
* Ensure that Jumper JP11 is at position B to give onboard 5V reference, Jumper JP8 is in position A to give VADJ from FMC connector, Jumper JP7 is in position A to supply LDOin with AVDD.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad469x/source_jumpers.png" hspace="20" width="300" />

* Connect the power supply to the DataStorm DAQ
* Plug the AC-DC adapter into an AC outlet

## Signal Source

AD463x is two channel multiplexed ADC, but on EVAL-AD4630-24-FMCZ has only two channel viz ch0 and ch1 is available to give a external signal source. rest of the channel from ch0 to ch1 is given a onboard fixed dc supply. For details refer product [link]. For channel ch0 and ch1 expects a differential signal but chx(-) channel is effectively grounded on EVAL-AD4630-24-FMCZ. So EVAL-AD4630-24-FMCZ ch0 and ch1 requires a signal within range of 0V to Vref i.e 5V , negative supply signal need to be bias or offset to make in range of 0-5V signal.

The Analog Discovery 2 is used as a signal generator to drive the AD463x input.

Install (if not already done) the [Digilent WaveForms] App.

Open the __WaveForms__ App and Click on __Wavegen__ in the left margin which opens a waveform window

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad463x/ad463x_signal_source.png" width="800" hspace="30"/>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_1.png" valign="middle" /> Click on __Channels__ and select 1   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_2.png" valign="middle" /> Select __Type__ as Sine   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_3.png" valign="middle" /> Select __Frequency__ or __Period__  
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_4.png" valign="middle" /> Set __Amplitude__ to 1V   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_5.png" valign="middle" /> Set __Offset__ to 1V   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_6.png" valign="middle" /> For Channel 2, Match the Channel 1 settings   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_7.png" valign="middle" /> Select the __Phase__ to 180 degrees for Inverse signal   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_8.png" valign="middle" /> Click on __No synchronization__ and select __Synchronized__ \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_9.png" valign="middle" /> Click __Run All__

### Software for no-OS access 

There are a few software components that need to be installed in order to run this demo successfully:

1. A SW terminal like [Tera Term VT](https://osdn.net/projects/ttssh2/releases/)  or [Putty](https://www.putty.org/) 

### Connect to the target terminal

* A wired Micro USB serial port connection between the host PC and the embedded target is required
* Launch a terminal program like [Tera Term VT](https://osdn.net/projects/ttssh2/releases/) or [Putty](https://www.putty.org/) and connect via __serial port__ to interact with the demo
* Select __115200__ baud
* __[Select the appropriate target COM port](https://superuser.com/questions/1059447/how-to-check-com-ports-in-windows-10)__


## Run the demonstration standalone for no‐OS (AD463x)

Simply power up the unit. No additional configuration is required. The bare metal application runs automatically and continuously streams analog measurement results across the serial port to be received and displayed in the terminal program running on the separate Windows PC.

#### ADC Mode Register Configuration
The initial mode parameter variables shown below will allow the no-OS application to configure the ADC to sample data in the respective mode.

_**NOTE**: This demo has AD4630 configured by default to receive 24-bit differential and 8-bit common mode data over 4-Lane on SPI Mode._

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad463x/ad463x_baremetal_mode_sel.png" width="600"/><br>

Data Output:

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad463x/ad463x_baremetal_output.png" width="800"/><br>

## Supported Design Configurations

The HDL design supports the following interface and clock mode configurations:

| | 1 Lane per channel | 2 Lane per channel | 4 Lane per channel |
| :--------- | :----- | :----- | :------ |
| SPI Mode | SDR | SDR | SDR |
| Echo Clock Mode | SDR & DDR | SDR & DDR | SDR & DDR |
| Master Clock Mode | SDR | SDR | SDR |

<br>
 
***

__[Return to AD463x Quick Start Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD463x-Platform-Quick-Start-Guide)__

<br>

[EVAL-AD4630-24]: https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/EVAL-AD4630-24.html
[TEI0022 Development Board]: <https://www.arrow.com/en/products/datastormdaq/trenz-electronic-gmbh>

[BNC male to SMB Female]: <https://www.amazon.com/DHT-Electronics-coaxial-assembly-female/dp/B00CSBL4PY/ref=sr_1_6?dchild=1&keywords=bnc+male+to+smb+female&qid=1630694557&sr=8-6>
[Digilent WaveForms]: <https://digilent.com/shop/software/digilent-waveforms/>
[Analog Discovery 2]: <https://digilent.com/shop/analog-discovery-2-100ms-s-usb-oscilloscope-logic-analyzer-and-variable-power-supply/>
[Discovery BNC adapter board]: <https://digilent.com/shop/bnc-adapter-for-analog-discovery/>

[link]: <https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/EVAL-AD4630-24.html>
