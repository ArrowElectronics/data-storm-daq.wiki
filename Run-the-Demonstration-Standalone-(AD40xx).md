The DataStorm DAQ development kit can be run as a standalone desktop computer. This hardware configuration requires a keyboard, mouse, and HDMI monitor.

## Configuration for local IIO Oscilloscope access
<br>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/data_storm_daq_platform_Int_digilent_2.png" width="1000"/>

The AD40xx Evaluation Platform in this configuration is comprised of the following components:
* Analog Devices [EVAL-AD4020FMCZ] data converter board
* DataStorm DAQ (Trenz Intel&reg; Cyclone&reg; V SoC [TEI0022 Development Board](https://www.arrow.com/en/products/datastormdaq/trenz-electronic-gmbh)) (includes 12VDC power supply) 
* Digilent [Analog Discovery 2] Signal Generator with dual outputs 
* Digilent [Discovery BNC adapter board]
* Two (2) [BNC Male to SMA Female] Cables
* Monitor with HDMI input
* HDMI cable
* Keyboard and Mouse with USB connectors
* Separate Windows PC running Digilent WaveForms App

### Configure BOOTSEL DIP Switches

Select the SD card as the boot source for the processor.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/bootsel_sw.png" width="600" hspace="40"/><br>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/datastorm_daq_bootsel.png" width="400" hspace="40"/><br>

### Configure FMC_VADJ DIP Switches

The FMC_VADJ power rails provide power to the EVAL-AD4020FMCZ via the FMC interface. This is an adjustable voltage. It must be set to 3.3V. Modify the VID_SW DIP switch settings to select 3.3V.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/vid_sw_3p3.png" width="700" hspace="40"/>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/datastorm_daq_vid_3p3.png" width="400" hspace="40"/>

### Assemble the Hardware

Follow the steps in the order shown below.

   - Insert the Micro SD card into the SD card slot
   - Insert the EVAL-AD4020FMCZ FMC connector into the FMC mating connector on the DataStorm DAQ board
   - Attach the monitor to the DataStorm DAQ using an HDMI cable
   - Attach the keyboard and mouse to the DataStorm DAQ using any of the 4 USB ports
   - Connect the Signal Generator to the EVAL-AD4020FMCZ SMA connectors
   - Connect the power supply to the DataStorm DAQ
   - Plug the AC-DC adapter into an AC outlet


### Signal Source

The AD4020 requires a Differential signal from a signal source. The EVAL-AD4020FMCZ, in its default configuration, requires the input signal to be centered around VCM=2.5V (as in yellow tag #5 below). Connect the Differential signal source to VIN+ and VIN- input of EVAL-AD4020FMCZ. 

Install (if not already done) the [Digilent WaveForms] App.

Open the __WaveForms__ App and Click on __Wavegen__ in the left margin which opens a waveform window

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad4020/ad40xx_wavegen.png" width="700" hspace="30"/>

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

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/images/boot_default.png" width="700" hspace="40"/><br>

### Enable voltage0 ADC channel

Select a Plot Channel to be displayed in _IIO Oscilloscope_. Click on the check box in the Plot Channel window adjacent to voltage0

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/images/iio_enable_voltage0.png" width="700" hspace="40"/><br>

### Capture Time Domain Signals

Select an appropriate number of Time Domain samples in the Plot Type window. Press the Capture / Stop button to begin the capture process. After viewing the waveform press the button again to stop the capture.

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad4020/time_domain_100khz.png" width="800" hspace="40"/><br>

### Capture Frequency Domain Signals with Frequency Markers enabled

Change the capture mode to Frequency Domain. Select an FFT Size and Average. Press the Capture / Stop button to begin the capture process. An FFT is continuously plotted. Note that larger FFT sizes provide a higher resolution but the screen updates more slowly. The x-axis is labeled “MHz” in the top right corner and the maximum frequency depends on the sampling frequency which is independent of the selected FFT size. After viewing the FFT press the button again to stop the capture.

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad4020/fre_domain_100khz_no_marker.png" width="800" hspace="40"/><br>

### Enable Frequency Markers

Right click in the _IIO Oscilloscope_ plot area. Select a marker option. Press the Capture / Stop button to begin the capture process with markers.

Note the information in the Marker window. This capture shows a signal source of 100 kHz with harmonic components.

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad4020/fre_domain_100khz_marker.png" width="800" hspace="40"/><br>

### Run the Example Applications

The LibIIO library API enables access to the converter data from C code, Python code, or MATLAB. A small sample of C and Python codes are provided for the reader and can be run natively on the DataStorm DAQ.

#### Review the Python source code

- Open a Terminal. To do this, either double click on the 'Terminal Emulator' icon on the Desktop or type CTRL + T.

        $ cd examples/python-examples
        $ thunar

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad4020/ad4020_python_local_terminal_emulator_1.png" width="600" hspace="40"/><br>

- Review the Python source code

        Double click on the file ad4020evb.py to review in the text editor

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad4020/ad4020_python_local_file_explorer_2.png" width="1000" hspace="40"/><br>

- Run the Python source code

        $ python3 ad4020evb.py

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad4020/ad4020_python_local_terminal_script_run_3.png" width="600" hspace="40"/><br>

This capture shows a signal source of 100 kHz with harmonic components.

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad4020/ad4020_python_local_output_4.png" width="600" hspace="40"/><br>

#### Review the C source code

- Open a Terminal. To do this, either double click on the 'Terminal Emulator' icon on the Desktop or type CTRL + T.

        $ cd examples/c-examples
        $ thunar

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad4020/ad4020_c_terminal_emulator_1.png" width="600" hspace="40"/><br>

- Review the C source code

        Double click on the file ad4020-iiostream.c to review in the text editor

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad4020/ad4020_c_local_file_explorer_2.png" width="600" hspace="40"/><br>

- Compile the C source code (Use -liio flag to dynamically link the LibIIO libraries)

        $ gcc ad4020-iiostream.c -o ad4020-iiostream -liio

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad4020/ad4020_c_local_source_compile_2.png" width="600" hspace="40"/><br>

- Run the C executable

        $ ./ad4020-iiostream

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad4020/ad4020_c_local_output_3.png" width="600" hspace="40"/><br>

### Shutting down the demo

* Power down the target. Launch a Root Terminal. Type the following  
  
        $ poweroff  

* Wait 30 seconds and then you can safely power down the DataStorm DAQ


***

__[Return to AD40XX Quick Start Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD40xx-Platform-Quick-Start-Guide)__

<br>

[EVAL-AD4020FMCZ]: <https://www.arrow.com/en/products/eval-ad4020fmcz/analog-devices>
[TEI0022 Development Board]: <https://www.arrow.com/en/products/datastormdaq/trenz-electronic-gmbh>  
[BNC Male to SMA Female]: <https://www.arrow.com/en/products/245101-04-m0.50/amphenol-rf>
[Digilent WaveForms]: <https://digilent.com/shop/software/digilent-waveforms/>
[Analog Discovery 2]: <https://digilent.com/shop/analog-discovery-2-100ms-s-usb-oscilloscope-logic-analyzer-and-variable-power-supply/>
[Discovery BNC adapter board]: <https://digilent.com/shop/bnc-adapter-for-analog-discovery/>