In addition to the DataStorm DAQ development kit running either  in standalone mode or remotely via Ethernet cable, it can also run for no-OS software while connected to computer via an usb cable.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad738x/ad738x_platform_Digilent_noOS.png" width="1000" hspace="40"/>

### Configuration for no-OS software access
The AD738x Evaluation Platform in this configuration is comprised of the following components:
* Analog Devices [EVAL-AD7380FMCZ] or [EVAL-AD7381FMCZ] data converter board
* DataStorm DAQ (Trenz Intel&reg; Cyclone&reg; V SoC [TEI0022 Development Board](https://www.arrow.com/en/products/datastormdaq/trenz-electronic-gmbh))(includes 12VDC power supply) 
* Digilent [Analog Discovery 2] Signal Generator with dual outputs 
* Digilent [Discovery BNC adapter board]
* Two (2) [BNC Male to SMB Female] Cable
* USB connectors

### Configure BOOTSEL DIP Switches

Select the SD card as the boot source for the processor.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/bootsel_sw.png" width="600" hspace="40"/><br>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/datastorm_daq_bootsel.png" width="400" hspace="40"/><br>

### Configure FMC_VADJ DIP Switches

The FMC_VADJ power rails provide power to the EVAL-AD738x-FMCZ via the FMC interface. This is an adjustable voltage. It must be set to 3.3V. Modify the VID_SW DIP switch settings to select 3.3V.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/vid_sw_3p3.png" width="700" hspace="40"/>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/datastorm_daq_vid_3p3.png" width="400" hspace="40"/>

### Assemble the Hardware

Follow the steps in the order shown below.

* Insert the Micro SD card into the SD card slot
* Insert the EVAL-AD738x-FMCZ FMC connector into the FMC mating connector on the DataStorm DAQ board
* Attach the monitor to the DataStorm DAQ using an HDMI cable
* Attach the keyboard and mouse to the DataStorm DAQ using any of the 4 USB ports
* Connect the Signal Generator to the EVAL-AD738x-FMCZ SMA connectors
* Ensure that Jumper LK4 is on position 3,4 for setting external reference to +3.3V, Jumper LK3 is in position 1,2 to to get +12V from FMC on the EVAL-AD738x-FMCZ board, Jumper LK5 is in position 3,4 to get onboard vlogic supply on AD738x.Ensure Jumper LK1 & LK2 is in position 1,2.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad738x/source_jumpers.png" hspace="20" width="300" />
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad738x/source_jumpers1.png" hspace="20" width="350" />

* Connect the power supply to the DataStorm DAQ
* Plug the AC-DC adapter into an AC outlet

## Signal Source

The AD738x requires a Differential signal from a signal source. AD738x accepts input voltage from GND to VCC centered around VCM=(GND-Vref)/2, and differential input full voltage swing equal to Vref, above which ADC conversion will saturate. The AD738x, in its default configuration, is setup with Vcc equal to +3.3V. Vref can be set to +2.5V / +3.3v from onboard supply(jumper LK4) or through internal Vref. Here Vref set to +3.3V external so AD738x requires the input signal to be centered around VCM equal to (Vref/2 i.e +3.3V/2) which can be externally given through VCM input on EVAL-AD738x-FMCZ. Connect the Differential signal source to AinA+ and AinA- input of AD738x. Give external noise free variable VCM supply to VCM input & adjust it in range 1V to 2V for better output in FFT plot. A single ended signal generator with 2 outputs can be used to generate the differential signals driving the AD738x inputs by setting second output to track first output in inverted mode on a signal generator.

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


## Run the demonstration standalone for no‐OS (AD738x)
Power up the unit using [this](https://github.com/ArrowElectronics/data-storm-daq/wiki/Run-the-no-OS-Demonstration-Standalone-(AD738x)) hardware configuration.

Application will be automatically run on the system boot up. No configuration is required.

_Note: The snapshot demo images are based on AD7380, But similarly it can be applicable for other AD738x platforms._

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad738x/ad7380_no_OS_output.png" width="800"/><br>
<br>

_Note:_ [Hdl design](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD738x-Platform-FPGA-Architecture) for AD738x is based on 2wire mode(SDIx2) for max adc data throughput so noOS driver supports 2wire mode upto 2Msps throughput and but can support 1wire mode upto 1Msps.<br>
<br>

***

__[Return to AD738x Quick Start Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD738x-Platform-Quick-Start-Guide)__

<br>

[EVAL-AD7380FMCZ]: <https://www.arrow.com/en/products/eval-ad7380fmcz/analog-devices>
[EVAL-AD7381FMCZ]: <https://www.arrow.com/en/products/eval-ad7381fmcz/analog-devices>
[TEI0022 Development Board]: <https://www.arrow.com/en/products/datastormdaq/trenz-electronic-gmbh>

[BNC male to SMB Female]: <https://www.amazon.com/DHT-Electronics-coaxial-assembly-female/dp/B00CSBL4PY/ref=sr_1_6?dchild=1&keywords=bnc+male+to+smb+female&qid=1630694557&sr=8-6>
[Digilent WaveForms]: <https://digilent.com/shop/software/digilent-waveforms/>
[Analog Discovery 2]: <https://digilent.com/shop/analog-discovery-2-100ms-s-usb-oscilloscope-logic-analyzer-and-variable-power-supply/>
[Discovery BNC adapter board]: <https://digilent.com/shop/bnc-adapter-for-analog-discovery/>


