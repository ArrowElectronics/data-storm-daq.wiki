The DataStorm DAQ development kit can be run as a standalone desktop computer. This hardware configuration requires a keyboard, mouse, and HDMI monitor

## Configuration for local IIO Oscilloscope access

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad463x/ad463x_platform_architecture.png" width="1000"/>

The AD463x demonstration uses AD4630-24&reg; Evaluation Platform in this configuration which is comprised of the following components:
* Analog Devices [EVAL-AD4630-24] (also known as EVAL-AD4630-24FMCZ) data converter board
* DataStorm DAQ (Trenz Intel&reg; Cyclone&reg; V SoC [TEI0022 Development Board]) (includes 12VDC power supply) 
* Digilent&reg; [Analog Discovery 2] Signal Generator with dual outputs 
* Digilent [Discovery BNC adapter board]
* Two (2) [BNC Male to SMA Male] Cable
* Monitor with HDMI input
* HDMI cable
* Keyboard and Mouse with USB connectors
* Separate Windows PC running Digilent WaveForms App

### Configure BOOTSEL DIP Switches

Select the SD card as the boot source for the processor.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/bootsel_sw.png" width="600" hspace="40"/><br>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/datastorm_daq_bootsel.png" width="400" hspace="40"/><br>

### Configure FMC_VADJ DIP Switches

The FMC_VADJ power rails provide power to the EVAL-AD4630-24FMCZ via the FMC interface. This is an adjustable voltage. It must be set to 3.3V. Modify the VID_SW DIP switch settings to select 3.3V.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/vid_sw_3p3.png" width="700" hspace="40"/>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/datastorm_daq_vid_3p3.png" width="400" hspace="40"/>

### Assemble the Hardware

Follow the steps in the order shown below.

* Insert the Micro SD card into the SD card slot
* Insert the EVAL-AD4630-24FMCZ FMC connector into the FMC mating connector on the DataStorm DAQ board
* Attach the monitor to the DataStorm DAQ using an HDMI cable
* Attach the keyboard and mouse to the DataStorm DAQ using any of the 4 USB ports
* Connect the Signal Generator to the EVAL-AD4630-24FMCZ SMA connectors
* Ensure that Jumper JP1 is at EN position as shown below

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad463x/ad469x_hw_jumpers.png" hspace="20" width="300" />

* Connect the power supply to the DataStorm DAQ
* Plug the AC-DC adapter into an AC outlet

## Signal Source

The AD463x requires a differential signal from a signal source. The EVAL-AD4630-24FMCZ, in its default configuration, requires the input signal to be centered around VCM=2.5V (as in yellow tag #5 below). Connect the Differential signal source to IN0+/IN1+ and IN0-/IN1- inputs of EVAL-AD4630-24FMCZ.

The Analog Discovery 2 is used as a signal generator to drive the AD463x input.

Install (if not already done) the [Digilent WaveForms] App.

Open the __WaveForms__ App and Click on __Wavegen__ in the left margin which opens a waveform window

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad463x/ad463x_signal_source.png" width="800" hspace="30"/>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_1.png" valign="middle" /> Click on __Channels__ and select 1   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_2.png" valign="middle" /> Select __Type__ as Sine   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_3.png" valign="middle" /> Select __Frequency__ or __Period__  
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_4.png" valign="middle" /> Set __Amplitude__ to 1V   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_5.png" valign="middle" /> Set __Offset__ to 2.5V   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_6.png" valign="middle" /> For Channel 2, Match the Channel 1 settings   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_7.png" valign="middle" /> Select the __Phase__ to 180 degrees for Inverse signal   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_8.png" valign="middle" /> Click on __No synchronization__ and select __Synchronized__ \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_9.png" valign="middle" /> Click __Run All__


## Supported Design Configurations

The HDL design supports the following interface and clock mode configurations:

| | 1 Lane per channel | 2 Lane per channel | 4 Lane per channel |
| :--------- | :----- | :----- | :------ |
| SPI Mode | SDR | SDR | SDR |
| Echo Clock Mode | SDR & DDR | SDR & DDR | SDR & DDR |
| Master Clock Mode | SDR | SDR | SDR |

## Run the demonstration standalone

Power up the unit and wait approximately 60 seconds for the unit to be fully functional.

_IIO Oscilloscope_ automatically launches during the Linux boot process. No further configuration is required, however the application also has a desktop icon in case the user needs to launch the application on demand.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad463x/ad4630_local_iioscope_start.png" width="700" hspace="40"/><br>

### Enable voltage0 ADC channel

Select a Plot Channel to be displayed in _IIO Oscilloscope_. Click on the check box in the Plot Channel window adjacent to voltage0. Right click on ad4630 in the Plot Channels window. Select voltage0 and rising edge as the trigger parameters. 

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad463x/ad4630_local_iioscope_chan_trigger.png" width="700" hspace="40"/><br>

### Capture Time Domain Signals

Select an appropriate number of Time Domain samples in the Plot Type window. Press the Capture / Stop button to begin the capture process.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad463x/ad4630_local_iioscope_timescope.png" width="900" hspace="40"/><br>

### Capture Frequency Domain Signals with Frequency Markers enabled

Change the capture mode to Frequency Domain. Select an FFT Size and Average. Press the Capture / Stop button to begin the capture process.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad463x/ad4630_local_iioscope_chan_fft.png" width="900" hspace="40"/><br>

Right click in the _IIO Oscilloscope_ plot area. Select Single Tone markers. Press the Capture / Stop button to begin the capture process with markers.

Note the information in the Marker window. This capture shows a signal source of 50 kHz with harmonic components.

_**NOTE:** This demo has AD463x configured by default to receive 24-bit differential and 8-bit common mode data over 4-Lane on SPI Mode._

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad463x/ad4630_local_iioscope_chan_fft_markers.png" width="900" hspace="40"/><br>

### Run the Example Applications

The LibIIO library API enables access to the converter data from C code, Python code, or MATLAB. A small sample of C and Python codes are provided for the reader and can be run natively on the DataStorm DAQ.

#### Review the Python source code

- Open the Terminal. Double click on the 'Terminal Emulator' icon on the Desktop

        $ cd examples/python-examples
        $ thunar

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad7768-1/ad7768-1_python_local_terminal_emulator_1.png" width="600" hspace="40"/><br>

- Review the Python source code

        - Double click on the file ad4630.py to review in the text editor
        - Select your preferred channel to obtain readings from that specific channel

_**NOTE:** This demo has AD463x configured by default to receive 24-bit differential and 8-bit common mode data over 4-Lane on SPI Mode._

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad463x/ad463x_local_python_file_explorer.png" width="900" hspace="40"/><br>

- Run the Python source code

        $ python3 ad4630.py

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad463x/ad463x_local_python_terminal.png" width="600" hspace="40"/><br>

This capture shows a signal source of 50 kHz with its harmonic components.

_**NOTE**: The following image shows the output data from Channel 0 of the 2 available channels in AD463x. The outputs from other channels can be obtained in a similar method by defining the relevant channel number in the given source code._

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad463x/ad463x_local_python_output.png" width="600" hspace="40"/><br>

#### Review the C source code

- Open the Terminal. Double click on the 'Terminal Emulator' icon on the Desktop

        $ cd examples/c-examples
        $ thunar

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad7768-1/ad7768-1_c_local_terminal_emulator_1.png" width="600" hspace="40"/><br>

- Review the C source code

        - Double click on the file ad4630-iiostream.c to review in the text editor
        - Select your preferred channel in the CHANNEL_NUMBER constant to obtain readings from that specific channel

_**NOTE:** This demo has AD463x configured by default to receive 24-bit differential and 8-bit common mode data over 4-Lane on SPI Mode._

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad463x/ad463x_local_c_file_explorer.png" width="900" hspace="40"/><br>

- Compile the C source code (Use -liio flag to dynamically link the LibIIO libraries)

        $ gcc ad4630-iiostream.c -o ad4630-iiostream -liio

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad463x/ad463x_local_c_compile.png" width="600" hspace="40"/><br>

- Run the C executable using sudo permissions. The password is **analog**.

        $ sudo ./ad4630-iiostream

_**NOTE**: The following image shows the output data from Channel 0 of the 2 available channels in AD463x. The outputs from other channels can be obtained in a similar method by defining the relevant channel number in the given source code._
<br>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad463x/ad463x_local_c_output.png" width="600" hspace="40"/><br>

### Shutting down the demo

* Power down the target. Launch a Root Terminal by double clicking on the root terminal icon. Type the following  
  
        $ poweroff  

* Wait 30 seconds and then you can safely power down the DataStorm DAQ

***

__[Return to AD463x Quick Start Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD463x-Platform-Quick-Start-Guide)__
<br>

[EVAL-AD4630-24]: <https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/EVAL-AD4630-24.html#eb-overview>
[TEI0022 Development Board]: <https://www.arrow.com/en/products/datastormdaq/trenz-electronic-gmbh>

[BNC male to SMA Male]: <https://www.amazon.com/SUPERBAT-Coaxial-Pigtail-90-Degree-RFCoaxial/dp/B087Q4SK3M/ref=sr_1_2_sspa?crid=LQSG3VRLX5X6&keywords=bnc+male+to+sma+male&qid=1646397004&sprefix=bnc+male+to+sma+ma%2Caps%2C329&sr=8-2-spons&psc=1&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUExTFk4TkswNUhRNzc1JmVuY3J5cHRlZElkPUEwMjE0Njg2MlM3SVVZM0dIMEJIQyZlbmNyeXB0ZWRBZElkPUEwMDc2NTc1VTE2QTYyUUMwQlZPJndpZGdldE5hbWU9c3BfYXRmJmFjdGlvbj1jbGlja1JlZGlyZWN0JmRvTm90TG9nQ2xpY2s9dHJ1ZQ==>
[Digilent WaveForms]: <https://digilent.com/shop/software/digilent-waveforms/>
[Analog Discovery 2]: <https://digilent.com/shop/analog-discovery-2-100ms-s-usb-oscilloscope-logic-analyzer-and-variable-power-supply/>
[Discovery BNC adapter board]: <https://digilent.com/shop/bnc-adapter-for-analog-discovery/>
[link]: <https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/eval-ad4696.html>