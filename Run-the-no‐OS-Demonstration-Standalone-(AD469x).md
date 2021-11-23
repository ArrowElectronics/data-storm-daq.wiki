In addition to the DataStorm DAQ development kit running either in standalone hardware configuration or remote configuration via an Ethernet cable, it can also run no-OS baremetal software while being connected to a PC via a USB cable.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad469x/ad469x_platform_noOS_digilent_2.png" width="1000"/>

### Configuration for no-OS software access
The AD469x demonstration uses AD4696® Evaluation Platform in this configuration which is comprised of the following components:
* Analog Devices [EV-AD4696-FMCZ] (also known as EVAL-AD4696-FMCZ) data converter board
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

The FMC_VADJ power rails provide power to the EVAL-AD4696-FMCZ via the FMC interface. This is an adjustable voltage. It must be set to 3.3V. Modify the VID_SW DIP switch settings to select 3.3V.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/vid_sw_3p3.png" width="700" hspace="40"/>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/datastorm_daq_vid_3p3.png" width="400" hspace="40"/>

### Assemble the Hardware

Follow the steps in the order shown below.

* Insert the Micro SD card into the SD card slot
* Insert the EVAL-AD4696-FMCZ FMC connector into the FMC mating connector on the DataStorm DAQ board
* Connect the Micro USB cable between the serial port of the DataStorm DAQ board and the host PC.
* Connect the Signal Generator to the EVAL-AD4696-FMCZ SMA connectors
* Ensure that Jumper JP11 is at position B to give onboard 5V reference, Jumper JP8 is in position A to give VADJ from FMC connector, Jumper JP7 is in position A to supply LDOin with AVDD.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad469x/source_jumpers.png" hspace="20" width="300" />

* Connect the power supply to the DataStorm DAQ
* Plug the AC-DC adapter into an AC outlet

## Signal Source

AD469x is sixteen channel multiplexed ADC, but on EVAL-AD4696-FMCZ has only two channel viz ch0 and ch1 is available to give a external signal source. rest of the channel from ch2 to ch15 is given a onboard fixed dc supply. For details refer product [link]. For channel ch0 and ch1 expects a differential signal but chx(-) channel is effectively grounded on EVAL-AD4696-FMCZ. So EVAL-AD4696-FMCZ ch0 and ch1 requires a signal within range of 0V to Vref i.e 5V , negative supply signal need to be bias or offset to make in range of 0-5V signal.

The Analog Discovery 2 is used as a signal generator to drive the AD469x input.

Install (if not already done) the [Digilent WaveForms] App.

Open the __WaveForms__ App and Click on __Wavegen__ in the left margin which opens a waveform widow

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad7606b/ad7606b_wavegen.png" width="800" hspace="30"/>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_1.png" valign="middle" /> Click on __Channels__ and select 1   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_2.png" valign="middle" /> Select __Type__ as Sine   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_3.png" valign="middle" /> Select __Frequency__ or __Period__  
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_4.png" valign="middle" /> Set __Amplitude__ to 1V   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_5.png" valign="middle" /> Set __Offset__ to 1V   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_6.png" valign="middle" /> Click __Run All__

### Software for no-OS access 

There are a few software components that need to be installed in order to run this demo successfully:

1. A SW terminal like [Tera Term VT](https://osdn.net/projects/ttssh2/releases/)  or [Putty](https://www.putty.org/) 

### Connect to the target terminal

* A wired Micro USB serial port connection between the host PC and the embedded target is required
* Launch a terminal program like [Tera Term VT](https://osdn.net/projects/ttssh2/releases/) or [Putty](https://www.putty.org/) and connect via __serial port__ to interact with the demo
* Select __115200__ baud
* __[Select the appropriate target COM port](https://superuser.com/questions/1059447/how-to-check-com-ports-in-windows-10)__


## Run the demonstration standalone for no‐OS (AD469x)

Simply power up the unit. No additional configuration is required. The bare metal application runs automatically and continuously streams analog measurement results across the serial port to be received and displayed in the terminal program running on the separate Windows PC.

### ADC Data Mode in HDL
The `data_mode` variable shown below will configure no-OS program to sample data in either staggered mode or continuous mode. This configuration is internal to the FPGA HDL design. 

_**NOTE:** The following example has been configured on AD4696 with outputs available from all 16 channels by default, which can be enabled in either Staggered or Continuous data modes._

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad469x/ad4696_no-OS_mode_select.png" width="600"/><br>

**Staggered Mode Output**

Setting the `data_mode` variable to 0 makes the data sample in a staggered manner. Internal HDL design will collect and send the data directly to the DMA and will not wait for progression cycle to complete. The next value of the respective channel will be updated in its next sequence only. Thus, the output on the terminal will be in a staggered manner. The length of step will depend on the number on other channels enabled (set to all 16 by default in the no-OS program) between the required channel. This mode supports both Standard Sequencer (`STD_SEQ_CONFIG`) and Advanced Sequencer data capture. Selecting any disabled channel will give the last state value from that corresponding channel in the terminal.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad469x/ad4696_no-OS_staggered_output.png" width="800"/><br>

**Continuous Mode Output**

Setting `data_mode` variable to 1 sets data sampling in the continuous mode. Internal HDL design will collect and buffer the ADC data till all enabled channel data is received in one progression cycle. It will then send the buffered data collectively to the DMA. Output on the terminal will be in a continuous data read. This mode only supports the `STD_SEQ_CONFIG` (Standard Sequencer) enabled and selecting any disabled channel will give output value as _0xdead_ from that corresponding channel in the terminal.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad469x/ad4696_no-OS_continuous_output.png" width="800"/><br>

<br>
 
***

__[Return to AD469x Quick Start Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD469x-Platform-Quick-Start-Guide)__

<br>

[EVAL-AD469x-FMCZ]: https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/eval-ad4696.html
[EV-AD4696-FMCZ]: https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/eval-ad4696.html
[TEI0022 Development Board]: <https://www.arrow.com/en/products/datastormdaq/trenz-electronic-gmbh>

[BNC male to SMB Female]: <https://www.amazon.com/DHT-Electronics-coaxial-assembly-female/dp/B00CSBL4PY/ref=sr_1_6?dchild=1&keywords=bnc+male+to+smb+female&qid=1630694557&sr=8-6>
[Digilent WaveForms]: <https://digilent.com/shop/software/digilent-waveforms/>
[Analog Discovery 2]: <https://digilent.com/shop/analog-discovery-2-100ms-s-usb-oscilloscope-logic-analyzer-and-variable-power-supply/>
[Discovery BNC adapter board]: <https://digilent.com/shop/bnc-adapter-for-analog-discovery/>

[link]: <https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/eval-ad4696.html>
