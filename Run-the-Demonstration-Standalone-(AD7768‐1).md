The DataStorm DAQ development kit is designed to run as a standalone desktop computer. Connect a keyboard, mouse and HDMI display to operate in this mode.

## Configuration for local IIO Oscilloscope access
<br>
The DataStorm DAQ development kit is designed to run as a standalone desktop computer. Connect a keyboard, mouse and HDMI display to operate in this mode.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad7768-1/ad7768-1_platform_Int_digilent.png" width="900" hspace="40"/>

The AD7768-1 Evaluation Platform in this configuration is comprised of the following components:
* Analog Devices [EVAL-AD7768-1-FMCZ] data converter board
* DataStorm DAQ (Trenz Intel&reg; Cyclone&reg; V SoC [TEI0022 Development Board](https://www.arrow.com/en/products/datastormdaq/trenz-electronic-gmbh))(includes 12VDC power supply) 
* Digilent [Analog Discovery 2] Signal Generator with dual outputs 
* Digilent [Discovery BNC adapter board]
* Two (2) [BNC Male to SMB Female] Cables
* Monitor with HDMI input
* HDMI cable
* Keyboard and Mouse with USB connectors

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

* Insert the Micro SD card into the SD card slot
* Insert the EVAL-AD7768-1-FMCZ FMC connector into the FMC mating connector on the DataStorm DAQ board
* Attach the monitor to the DataStorm DAQ using an HDMI cable
* Attach the keyboard and mouse to the DataStorm DAQ using any of the 4 USB ports
* Connect the Signal Generator to the EVAL-AD7768-1-FMCZ SMA connectors
* Ensure that Jumper VINSEL is in position B EVAL-AD7768-1 board, for it to be powered via the FMC connector

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad7768-1/power_source_jumpers.png" hspace="20" width="300" />

* Connect the power supply to the DataStorm DAQ
* Plug the AC-DC adapter into an AC outlet

## Signal Source

The AD7768-1 requires a Differential signal from a signal source. AD7768-1 accepts input voltage from AVSS to AVDD1 centered around VCM=(AVDD1-AVSS)/2, and differential input full swing equal to Vref, above which  ADC conversion will saturate. The AD7768-1, in its default configuration, is setup with Vref equal to 4.096V, VDD equal to 5V & VSS equal to GND. VSS can be changes to -2.5V from onboard GAVSSA or through external supply. So by default AD7768-1 requires the input signal to be centered around VCM equal to 2.5V which can be externally given through VCM input on AD7768-1-FMCZ. Connect the Differential signal source to VIN+ and VIN- input of AD7768-1. Give external noise free variable VCM supply to VCM input & adjust it in range 2V to 3.5V for better output. A single ended signal generator with 2 outputs can be used to generate the differential signals driving the AD7768-1 inputs. 

 However, the EVAL-AD7768-1FMCZ board is set up to use the ADA4807 buffers which offset the inputs by __VCOM__. __VCOM__ starts out as an output __(VCM_OUT)__ from the AD7768-1 at (AVDD1-AVSS)/2 and goes through select jumpers (0 ohm resistors) VCM, and unity gain voltage follower as seen below. This means that the user is expected to provide a true differential input centered at AVSS, and the VCOM takes care of shifting it up.

By default, VCM is set to position A.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad7768-1/ad7768-1_vcom.png" hspace="40" width="800" />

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


## Run the demonstration standalone

Power up the unit using [this](https://github.com/ArrowElectronics/data-storm-daq/wiki/Install-Required-Hardware-(AD7768‐1)#configuration-for-local-iio-oscilloscope-access) hardware configuration. Wait approximately 60 seconds for the unit to be fully functional.

_IIO Oscilloscope_ will be automatically launched on the system desktop. No configuration is required.

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad7768-1/boot_default_ad7768-1.png" width="700" hspace="40"/><br>

### Enable voltage0 ADC channel

Select a Plot Channel to be displayed in IIO Oscilloscope. Click on the check box in the Plot Channel window adjacent to voltage0

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad7768-1/iio_enable_voltage0_ad7768-1_local.png" width="700" hspace="40"/><br>

### Capture Time Domain Signals

Select an appropriate number of Time Domain samples in the Plot Type window. Press the Capture / Stop button to begin the capture process.

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad7768-1/time_domain_10khz_ad7768-1_local.png" width="900" hspace="50"/><br>

### Capture Frequency Domain Signals with Frequency Markers enabled

Change the capture mode to Frequency Domain. Select an FFT Size and Average. Press the Capture / Stop button to begin the capture process.

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad7768-1/ad7768_1_10kHz_fft_admx1002.png" width="900" hspace="50"/><br>

Right click in the _IIO Oscilloscope_ plot area. Select Single Tone markers. Press the Capture / Stop button to begin the capture process with markers.

Note the information in the Marker window. This capture shows a signal source of 10 khz with harmonic components.

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad7768-1/ad7768-1_10kHz_markers_admx1002.png" width="900" hspace="50"/><br>

### Run the Example Applications

The LibIIO library API enables access to the converter data from C code, Python code, or MATLAB. A small sample of C and Python codes are provided for the reader and can be run natively on the DataStorm DAQ.

#### Review the Python source code

- Open a Terminal Emulator. Double click on the 'Terminal Emulator' icon on the Desktop

        $ cd examples/python-examples
        $ thunar

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad7768-1/ad7768-1_python_local_terminal_emulator_1.png" width="600" hspace="40"/><br>

- Review the Python source code

        Double click on the file ad7768evb-1.py to review in the text editor

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad7768-1/ad7768-1_python_local_file_manager_2.png" width="1000" hspace="40"/><br>

- Run the Python source code

        $ python3 ad7768evb-1.py

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad7768-1/ad7768-1_python_local_terminal_output_3.png" width="600" hspace="40"/><br>

This capture shows a signal source of 10 kHz with harmonic components.

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad7768-1/ad7768-1_python_local_output_4.png" width="600" hspace="40"/><br>

#### Review the C source code

- Open a Terminal Emulator. Double click on the 'Terminal Emulator' icon on the Desktop

        $ cd examples/c-examples
        $ thunar

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad7768-1/ad7768-1_c_local_terminal_emulator_1.png" width="600" hspace="40"/><br>

- Review the C source code

        Double click on the file ad7768-1-iiostream.c to review in the text editor

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad7768-1/ad7768-1_c_local_file_manager_2.png" width="1000" hspace="40"/><br>

- Compile the C source code (Use -liio flag to dynamically link the LibIIO libraries)

        $ gcc ad7768-1-iiostream.c -o ad7768-1-iiostream -liio

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad7768-1/ad7768-1_c_local_source_compile_3.png" width="600" hspace="40"/><br>

- Run the C executable

        $ ./ad7768-1-iiostream

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad7768-1/ad7768-1_c_local_output_4.png" width="600" hspace="40"/><br>

### Shutting down the demo

* Power down the target. Launch a Root Terminal. Type the following  
  
        $ poweroff  

* Wait 30 seconds and then you can safely power down the DataStorm DAQ

***

__[Return to AD7768-1 Quick Start Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7768‐1-Platform-Quick-Start-Guide)__

<br>

[EVAL-AD7768-1-FMCZ]: <https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/EVAL-AD7768-1.html#eb-overview>
[TEI0022 Development Board]: <https://www.arrow.com/en/products/datastormdaq/trenz-electronic-gmbh>

[BNC male to SMB Female]: <https://www.amazon.com/DHT-Electronics-coaxial-assembly-female/dp/B00CSBL4PY/ref=sr_1_6?dchild=1&keywords=bnc+male+to+smb+female&qid=1630694557&sr=8-6>
[Digilent WaveForms]: <https://digilent.com/shop/software/digilent-waveforms/>
[Analog Discovery 2]: <https://digilent.com/shop/analog-discovery-2-100ms-s-usb-oscilloscope-logic-analyzer-and-variable-power-supply/>
[Discovery BNC adapter board]: <https://digilent.com/shop/bnc-adapter-for-analog-discovery/>
