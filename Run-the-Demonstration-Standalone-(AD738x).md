
The DataStorm DAQ development kit is designed to run as a standalone desktop computer. Connect a keyboard, mouse and HDMI display to operate in this mode

## Configuration for local IIO Oscilloscope access

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad738x/ad738x_platform_Int_digilent_2.png" width="1100"/>

The AD738x demonstration uses AD7380® or AD7381® Evaluation Platform in this configuration which is comprised of the following components:
* Analog Devices [EVAL-AD7380FMCZ] or [EVAL-AD7381FMCZ] data converter board
* DataStorm DAQ (Trenz Intel&reg; Cyclone&reg; V SoC [TEI0022 Development Board] ) (includes 12VDC power supply) 
* Digilent [Analog Discovery 2] Signal Generator with dual outputs 
* Digilent [Discovery BNC adapter board]
* Two (2) [BNC male to SMB Female] Cables
* Monitor with HDMI input
* HDMI cable
* Keyboard and Mouse with USB connectors
* Separate Windows PC running Digilent WaveForms App

### Configure BOOTSEL DIP Switches

Select the SD card as the boot source for the processor.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/bootsel_sw.png" width="600" hspace="40"/><br>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/datastorm_daq_bootsel.png" width="400" hspace="40"/><br>

### Configure FMC_VADJ DIP Switches

The FMC_VADJ power rails provide power to the EVAL-AD738xFMCZ via the FMC interface. This is an adjustable voltage. It must be set to 3.3V. Modify the VID_SW DIP switch settings to select 3.3V.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/vid_sw_3p3.png" width="700" hspace="40"/>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/datastorm_daq_vid_3p3.png" width="400" hspace="40"/>

### Assemble the Hardware

Follow the steps in the order shown below.

* Insert the Micro SD card into the SD card slot
* Insert the EVAL-AD738xFMCZ FMC connector into the FMC mating connector on the DataStorm DAQ board
* Attach the monitor to the DataStorm DAQ using an HDMI cable
* Attach the keyboard and mouse to the DataStorm DAQ using any of the 4 USB ports
* Connect the Signal Generator to the EVAL-AD738xFMCZ SMA connectors
* Ensure that Jumper LK4 is on position 3,4 for setting external reference to +3.3V, Jumper LK3 is in position 1,2 to to get +12V from FMC on the EVAL-AD738xFMCZ board, Jumper LK5 is in position 3,4 to get onboard vlogic supply on AD738x. Ensure Jumper LK1 & LK2 is in position 1,2.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad738x/source_jumpers.png" hspace="20" width="300" />
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad738x/source_jumpers1.png" hspace="20" width="350" />

* Connect the power supply to the DataStorm DAQ
* Plug the AC-DC adapter into an AC outlet

## Signal Source

The AD738x requires a Differential signal from a signal source. The EVAL-AD738xFMCZ, in its default configuration, requires the input signal to be centered around VCM=3.3V/2. Connect the Differential signal source to VIN+ and VIN- input of the EVAL-AD738xFMCZ.

Install (if not already done) the [Digilent WaveForms] App.

Open the __WaveForms__ App and Click on __Wavegen__ in the left margin which opens a waveform window

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad738x/eval-ad738xFMCZ_wavegen.png" width="700" hspace="30"/>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_1.png" valign="middle" /> Click on __Channels__ and select 2   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_2.png" valign="middle" /> Select __Type__ as Sine   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_3.png" valign="middle" /> Select __Frequency__ or __Period__  
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_4.png" valign="middle" /> Set __Amplitude__ to 1.65V   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_5.png" valign="middle" /> Set __Offset__ (Common Mode Voltage) to 0V   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_6.png" valign="middle" /> For Channel 2, Match the Channel 1 settings   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_7.png" valign="middle" /> Select the __Phase__ to 180 degrees for Inverse signal   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_8.png" valign="middle" /> Click on __No synchronization__ and select __Synchronized__ \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_9.png" valign="middle" /> Click __Run All__

## Run the demonstration standalone

Power up the unit and wait approximately 60 seconds for the unit to be fully functional.

_IIO Oscilloscope_ automatically launches during the Linux boot process. No further configuration is required, however the application also has a desktop icon in case the user needs to launch the application on demand.

_Note: The snapshot demo images are based on AD7380, But similarly it can be applicable for other AD738x platforms._

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad738x/boot_default_ad38x.png" width="700" hspace="40"/><br>

### Enable voltage0 ADC channel

Select a Plot Channel to be displayed in _IIO Oscilloscope_. Click on the check box in the Plot Channel window adjacent to voltage0. Right click on ad7380 in the Plot Channels window. Select voltage0 and rising edge as the trigger parameters. 

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad738x/iio_enable_voltage0_trigger_ad738x.png" width="700" hspace="40"/><br>

### Capture Time Domain Signals

Select an appropriate number of Time Domain samples in the Plot Type window. Press the Capture / Stop button to begin the capture process.

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad738x/ad738x_100kHz_admx1002.png" width="900" hspace="40"/><br>

### Capture Frequency Domain Signals with Frequency Markers enabled

Change the capture mode to Frequency Domain. Select an FFT Size and Average. Press the Capture / Stop button to begin the capture process.

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad738x/ad738x_100kHz_fft_admx1002.png" width="900" hspace="40"/><br>

Right click in the _IIO Oscilloscope_ plot area. Select Single Tone markers. Press the Capture / Stop button to begin the capture process with markers.

Note the information in the Marker window. This capture shows a signal source of 100 kHz with harmonic components.

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad738x/ad738x_100kHz_markers_admx1002.png" width="900" hspace="40"/><br>

### Run the Example Applications

The LibIIO library API enables access to the converter data from C code, Python code, or MATLAB. A small sample of C and Python codes are provided for the reader and can be run natively on the DataStorm DAQ.

_Note: The snapshot demo images are based on AD7380, But similarly it can be applicable for other AD738x platforms._

#### Review the Python source code

- Open a Terminal. To do this, either double click on the 'Terminal Emulator' icon on the Desktop or type CTRL +T.

        $ cd examples/python-examples
        $ thunar

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad7768-1/ad7768-1_python_local_terminal_emulator_1.png" width="600" hspace="40"/><br>

- Review the Python source code

        - Double click on the file ad7380fmcz.py to review in the text editor
        - Select your preferred channel to obtain readings from that specific channel

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad738x/ad738x_python_example_file_explorer.png" width="900" hspace="40"/><br>

- Run the Python source code

        $ python3 ad7380fmcz.py

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad738x/ad738x_python_example_terminal.png" width="600" hspace="40"/><br>

This capture shows a signal source of 100 kHz with harmonic components.

_**NOTE**: The following image shows the output data from Channel 0 of the 2 available channels in AD738x. The outputs from other channels can be obtained in a similar method by defining the relevant channel number in the given source code._
<br>

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad738x/ad738x_python_example_output.png" width="600" hspace="40"/><br>

#### Review the C source code

- Open a Terminal. To do this, either double click on the 'Terminal Emulator' icon on the Desktop or type CTRL +T.

        $ cd examples/c-examples
        $ thunar

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad7768-1/ad7768-1_c_local_terminal_emulator_1.png" width="600" hspace="40"/><br>

- Review the C source code

        - Double click on the file ad7380-iiostream.c to review in the text editor
        - Select your preferred channel in the CHANNEL_NUMBER constant to obtain readings from that specific channel

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad738x/ad738x_c_example_file_explorer.png" width="900" hspace="40"/><br>

- Compile the C source code (Use -liio flag to dynamically link the LibIIO libraries)

        $ gcc ad7380-iiostream.c -o ad7380-iiostream -liio

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad738x/ad738x_c_example_compile.png" width="600" hspace="40"/><br>

- Run the C executable

        $ ./ad7380-iiostream

_**NOTE**: The following image shows the output data from Channel 0 of the 2 available channels in AD738x. The outputs from other channels can be obtained in a similar method by defining the relevant channel number in the given source code._
<br>

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad738x/ad738x_c_example_output.png" width="600" hspace="40"/><br>

### Shutting down the demo

* Power down the target. Launch a Root Terminal by double clicking on the root terminal icon. Type the following  
  
        $ poweroff  

* Wait 30 seconds and then you can safely power down the DataStorm DAQ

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
