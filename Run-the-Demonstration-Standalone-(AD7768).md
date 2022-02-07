The DataStorm DAQ development kit can be run as a standalone desktop computer. This hardware configuration requires a keyboard, mouse, and HDMI monitor.

## Configuration for standalone IIO Oscilloscope access

<br>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad7768/ad7768_platform_Int_digilent_2.png" width="1000"/>

The AD7768 Evaluation Platform in this configuration is comprised of the following components:
* Analog Devices [EVAL-AD7768FMCZ] (also Known As EVAL-AD7768) data converter board
* DataStorm DAQ (Trenz Intel&reg; Cyclone&reg; V SoC [TEI0022 Development Board]) (includes 12VDC power supply) 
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

The FMC_VADJ power rails provide power to the EVAL-AD7768FMCZ via the FMC interface. This is an adjustable voltage. It must be set to 3.3V. Modify the VID_SW DIP switch settings to select 3.3V.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/vid_sw_3p3.png" width="700" hspace="40"/>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/datastorm_daq_vid_3p3.png" width="400" hspace="40"/>

### Assemble the Hardware

Follow the steps in the order shown below.

* Insert the Micro SD card into the SD card slot
* Insert the EVAL-AD7768FMCZ FMC connector into the FMC mating connector on the DataStorm DAQ board
* Attach the monitor to the DataStorm DAQ using an HDMI cable
* Attach the keyboard and mouse to the DataStorm DAQ using any of the 4 USB ports
* Connect the Signal Generator to the EVAL-AD7768FMCZ SMA connectors
* Ensure that Jumper LK1 is in position B and LK2 is in position A on the EVAL-AD7768 board, for it to be powered via the FMC connector
* Ensure that Jumpers SLP1 and SLP2 are in positions A (default) on the EVAL-AD7768 board

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad7768/power_source_jumpers.png" hspace="20" width="300" />

* Connect the power supply to the DataStorm DAQ
* Plug the AC-DC adapter into an AC outlet

## Signal Source

A signal generator with 2 outputs is used to generate the differential signals driving the AD7768 inputs. The AD7768 expects the input signals to swing between AVSS and AVDD1 (+5V on the EVAL-AD7768 board). This means that the user is expected to provide a true differential input centered at VCOM (AVDD1-AVSS)/2  (as in yellow tag #5 below).

Install (if not already done) the [Digilent WaveForms] App.

Open the __WaveForms__ App and Click on __Wavegen__ in the left margin which opens a waveform window

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad7768/ad7768_wavegen.png" width="700" hspace="30"/>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_1.png" valign="middle" /> Click on __Channels__ and select 2   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_2.png" valign="middle" /> Select __Type__ as Sine   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_3.png" valign="middle" /> Select __Frequency__ or __Period__  
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_4.png" valign="middle" /> Set __Amplitude__ to 2V   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_5.png" valign="middle" /> Set __Offset__ (Common Mode Voltage) to 2.5V   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_6.png" valign="middle" /> For Channel 2, Match the Channel 1 settings   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_7.png" valign="middle" /> Select the __Phase__ to 180 degrees for Inverse signal   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_8.png" valign="middle" /> Click on __No synchronization__ and select __Synchronized__ \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_9.png" valign="middle" /> Click __Run All__

## Run the demonstration standalone
Power up the unit and wait approximately 60 seconds for the unit to be fully functional.

_IIO Oscilloscope_ automatically launches during the Linux boot process. No further configuration is required, however the application also has a desktop icon in case the user needs to launch the application on demand.

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/images/boot_default_ad7768.png" width="700" hspace="40"/><br>

### Enable voltage0 ADC channel

Select a Plot Channel to be displayed in _IIO Oscilloscope_. Click on the check box in the Plot Channel window adjacent to voltage0. Right click on axi-ad7768-adc in the Plot Channels window. Select voltage0 and rising edge as the trigger parameters. 

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/images/iio_enable_voltage0_trigger_ad7768.png" width="700" hspace="40"/><br>

### Capture Time Domain Signals

Select an appropriate number of Time Domain samples in the Plot Type window. Press the Capture / Stop button to begin the capture process.

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad7768/ad7768_10kHz_admx1002.png" width="700" hspace="40"/><br>

### Capture Frequency Domain Signals with Frequency Markers enabled

Change the capture mode to Frequency Domain. Select an FFT Size and Average. Press the Capture / Stop button to begin the capture process.

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad7768/ad7768_10kHz_fft_admx1002.png" width="700" hspace="40"/><br>

Right click in the _IIO Oscilloscope_ plot area. Select Single Tone markers. Press the Capture / Stop button to begin the capture process with markers.

Note the information in the Marker window. This capture shows a signal source of 10 kHz with harmonic components.

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad7768/ad7768_10kHz_markers_admx1002.png" width="700" hspace="40"/><br>

### Run the Example Applications

The LibIIO library API enables access to the converter data from C code, Python code, or MATLAB. A small sample of C and Python codes are provided for the reader and can be run natively on the DataStorm DAQ.

#### Review the Python source code

- Open a Terminal Emulator. To do this, either double click on the 'Terminal Emulator' icon on the Desktop or type CTRL + T.

        $ cd examples/python-examples
        $ thunar

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad7768-1/ad7768-1_python_local_terminal_emulator_1.png" width="600" hspace="40"/><br>

- Review the Python source code

        - Double click on the file ad7768evb.py to review in the text editor
        - Select your preferred channel to obtain readings from that specific channel

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad7768/ad7768_python_local_file_explorer_2.png" width="1000" hspace="40"/><br>

- Run the Python source code

        $ python3 ad7768evb.py

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad7768/ad7768_python_local_script_run_3.png" width="600" hspace="40"/><br>

This capture shows a signal source of 10 kHz with harmonic components.

_**NOTE**: The following image shows the output data from Channel 0 of the 8 available channels in AD7768. The outputs from other channels can be obtained in a similar method by defining the relevant channel number in the given source code._
<br>

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad7768/ad7768_python_local_output_4.png" width="600" hspace="40"/><br>

#### Review the C source code

- Open a Terminal Emulator. Double click on the 'Terminal Emulator' icon on the Desktop

        $ cd examples/c-examples
        $ thunar

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad7768-1/ad7768-1_c_local_terminal_emulator_1.png" width="600" hspace="40"/><br>

- Review the C source code

        - Double click on the file ad7768-iiostream.c to review in the text editor
        - Select your preferred channel in the CHANNEL_NUMBER constant to obtain readings from that specific channel

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad7768/ad7768_c_local_file_explorer_2.png" width="1000" hspace="40"/><br>

- Compile the C source code (Use -liio flag to dynamically link the LibIIO libraries)

        $ gcc ad7768-iiostream.c -o ad7768-iiostream -liio

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad7768/ad7768_c_local_compile_3.png" width="600" hspace="40"/><br>

- Run the C executable

        $ ./ad7768-iiostream

_**NOTE**: The following image shows the output data from Channel 0 of the 8 available channels in AD7768. The outputs from other channels can be obtained in a similar method by defining the relevant channel number in the given source code._
<br>

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad7768/ad7768_c_local_output_3.png" width="600" hspace="40"/><br>

### Shutting down the demo

* Power down the target. Launch a Root Terminal by double clicking on the root terminal icon. Type the following  
  
        $ poweroff  

* Wait 30 seconds and then you can safely power down the DataStorm DAQ

***

__[Return to AD7768 Quick Start Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7768-Platform-Quick-Start-Guide)__

[EVAL-AD7768FMCZ]: <https://www.arrow.com/en/products/search?cat=&q=EVAL-AD7768FMCZ&r=true>
[TEI0022 Development Board]: <https://www.arrow.com/en/products/datastormdaq/trenz-electronic-gmbh>

[BNC male to SMB Female]: <https://www.amazon.com/DHT-Electronics-coaxial-assembly-female/dp/B00CSBL4PY/ref=sr_1_6?dchild=1&keywords=bnc+male+to+smb+female&qid=1630694557&sr=8-6>
[Digilent WaveForms]: <https://digilent.com/shop/software/digilent-waveforms/>
[Analog Discovery 2]: <https://digilent.com/shop/analog-discovery-2-100ms-s-usb-oscilloscope-logic-analyzer-and-variable-power-supply/>
[Discovery BNC adapter board]: <https://digilent.com/shop/bnc-adapter-for-analog-discovery/>

