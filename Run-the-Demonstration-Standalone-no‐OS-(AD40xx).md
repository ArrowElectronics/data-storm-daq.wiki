In addition to the DataStorm DAQ development kit running either  in standalone mode or remotely via Ethernet cable, it can also run for no-OS software while connected to computer via an usb cable.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad4020/data_storm_daq_platform_noOS_digilent.png" width="1000" hspace="40"/>

### Configuration for no-OS software access

The AD40xx Evaluation Platform in this configuration is comprised of the following components:
* Analog Devices [EVAL-AD400x-FMCZ] data converter board
* DataStorm DAQ (Trenz Intel&reg; Cyclone&reg; V SoC [TEI0022 Development Board](https://www.arrow.com/en/products/datastormdaq/trenz-electronic-gmbh)) (includes 12VDC power supply) 
* Digilent [Analog Discovery 2] Signal Generator with dual outputs 
* Digilent [Discovery BNC adapter board]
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

1. Insert the Micro SD card into the SD card slot
1. Insert the EVAL-AD400x-FMCZ FMC connector into the FMC mating connector on the DataStorm DAQ board
1. Connect the Signal Generator to the EVAL-AD400x-FMCZ SMA connectors
1. Connect the power supply to the DataStorm DAQ
1. Plug the AC-DC adapter into an AC outlet


### Signal Source

 The AD4020 requires a Differential signal from a signal generator. AD4020 accepts input voltage from -Vref to Vref centered around VCM, and input full swing equal to Vref, above which  ADC conversion will saturate. The AD4020, in its default configuration, is setup with Vref equal to VDD i.e 5v and converts VCM = VDD/2 through onboards register dividers. So AD4020 requires the input signal to be centered around VCM=2.5V. Connect the Differential signal source to VIN+ and VIN- input of AD4020. A single ended signal generator with 2 outputs can be used to generate the differential signals driving the AD40xx inputs.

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


## Run the demonstration standalone for no‐OS (AD4020)
Power up the unit using [this](https://github.com/ArrowElectronics/data-storm-daq/wiki/Run-the-Demonstration-Standalone-no%E2%80%90OS-(AD40xx)#configuration-for-no-os-software-access) hardware configuration.

Application will be automatically run on the system boot up. No configuration is required.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad4020/ad4020_offload_adc_data_noos.png" width="900" hspace="40"/><br>

***

__[Return to AD40XX Quick Start Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD40xx-Platform-Quick-Start-Guide)__

<br>

[EVAL-AD400x-FMCZ]: <https://www.arrow.com/en/products/search?cat=&q=EVAL-AD400x-FMCZ&r=true>
[TEI0022 Development Board]: <https://www.arrow.com/en/products/datastormdaq/trenz-electronic-gmbh>  
[BNC to SMA]: <https://www.arrow.com/en/products/245101-04-m0.50/amphenol-rf>
[Digilent WaveForms]: <https://digilent.com/shop/software/digilent-waveforms/>
[Analog Discovery 2]: <https://digilent.com/shop/analog-discovery-2-100ms-s-usb-oscilloscope-logic-analyzer-and-variable-power-supply/>
[Discovery BNC adapter board]: <https://digilent.com/shop/bnc-adapter-for-analog-discovery/>
