The DataStorm DAQ development kit can be run as a standalone desktop computer. This hardware configuration requires a keyboard, mouse, and HDMI monitor

## Configuration for local IIO Oscilloscope access

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad469x/ad469x_platform_Int_digilent_2.png" width="1000"/>

The AD469x demonstration uses AD4696&reg; Evaluation Platform in this configuration which is comprised of the following components:
* Analog Devices [EVAL-AD4696] (also known as EVAL-AD4696FMCZ) data converter board
* DataStorm DAQ (Trenz Intel&reg; Cyclone&reg; V SoC [TEI0022 Development Board]) (includes 12VDC power supply) 
* Digilent&reg; [Analog Discovery 2] Signal Generator with dual outputs 
* Digilent [Discovery BNC adapter board]
* One (1) [BNC Male to SMB Female] Cable
* Monitor with HDMI input
* HDMI cable
* Keyboard and Mouse with USB connectors
* Separate Windows PC running Digilent WaveForms App

### Configure BOOTSEL DIP Switches

Select the SD card as the boot source for the processor.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/bootsel_sw.png" width="600" hspace="40"/><br>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/datastorm_daq_bootsel.png" width="400" hspace="40"/><br>

### Configure FMC_VADJ DIP Switches

The FMC_VADJ power rails provide power to the EVAL-AD4696FMCZ via the FMC interface. This is an adjustable voltage. It must be set to 3.3V. Modify the VID_SW DIP switch settings to select 3.3V.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/vid_sw_3p3.png" width="700" hspace="40"/>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/datastorm_daq_vid_3p3.png" width="400" hspace="40"/>

### Assemble the Hardware

Follow the steps in the order shown below.

* Insert the Micro SD card into the SD card slot
* Insert the EVAL-AD4696FMCZ FMC connector into the FMC mating connector on the DataStorm DAQ board
* Attach the monitor to the DataStorm DAQ using an HDMI cable
* Attach the keyboard and mouse to the DataStorm DAQ using any of the 4 USB ports
* Connect the Signal Generator to the EVAL-AD4696FMCZ SMA connectors
* Ensure that Jumper JP11 is at position B to give onboard 5V reference, Jumper JP8 is in position A to give VADJ from FMC connector, Jumper JP7 is in position A to supply LDOin with AVDD.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad469x/source_jumpers.png" hspace="20" width="300" />

* Connect the power supply to the DataStorm DAQ
* Plug the AC-DC adapter into an AC outlet

## Signal Source

AD469x is sixteen channel multiplexed ADC, but on EVAL-AD4696FMCZ has only two channel viz ch0 and ch1 is available to give a external signal source. rest of the channel from ch2 to ch15 is given a onboard fixed dc supply. For details refer product [link]. For channel ch0 and ch1 expects a differential signal but chx(-) channel is effectively grounded on EVAL-AD4696FMCZ. So EVAL-AD4696FMCZ ch0 and ch1 requires a signal within range of 0V to Vref i.e 5V , negative supply signal need to be bias or offset to make in range of 0-5V signal.

The Analog Discovery 2 is used as a signal generator to drive the AD469x input.

Install (if not already done) the [Digilent WaveForms] App.

Open the __WaveForms__ App and Click on __Wavegen__ in the left margin which opens a waveform window

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad469x/ad469x_wavegen.png" width="800" hspace="30"/>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_1.png" valign="middle" /> Click on __Channels__ and select 1   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_2.png" valign="middle" /> Select __Type__ as Sine   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_3.png" valign="middle" /> Select __Frequency__ or __Period__  
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_4.png" valign="middle" /> Set __Amplitude__ to 1V   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_5.png" valign="middle" /> Set __Offset__ to 1V   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_6.png" valign="middle" /> Click __Run All__

## Run the demonstration standalone

Power up the unit and wait approximately 60 seconds for the unit to be fully functional.

_IIO Oscilloscope_ automatically launches during the Linux boot process. No further configuration is required, however the application also has a desktop icon in case the user needs to launch the application on demand. For configuring other features of AD469x follow [this link].

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad469x/ad4696_local_iioscope.png" width="700" hspace="40"/><br>

### Enable voltage0 ADC channel

Select a Plot Channel to be displayed in _IIO Oscilloscope_. Click on the check box in the Plot Channel window adjacent to voltage0. Right click on axi-ad469x-adc in the Plot Channels window. Select voltage0 and rising edge as the trigger parameters. 

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad469x/ad4696_local_iioscope_chan_select.png" width="700" hspace="40"/><br>

### Capture Time Domain Signals

Select an appropriate number of Time Domain samples in the Plot Type window. Press the Capture / Stop button to begin the capture process.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad469x/ad4696_local_iioscope_time_scope.png" width="900" hspace="40"/><br>

### Capture Frequency Domain Signals with Frequency Markers enabled

Change the capture mode to Frequency Domain. Select an FFT Size and Average. Press the Capture / Stop button to begin the capture process.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad469x/ad4696_local_iioscope_fft_no_markers.png" width="900" hspace="40"/><br>

Right click in the _IIO Oscilloscope_ plot area. Select Single Tone markers. Press the Capture / Stop button to begin the capture process with markers.

Note the information in the Marker window. This capture shows a signal source of 10 kHz with harmonic components in Staggered Mode and [only Channel 0 enabled](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD469x-configuration-from-IIOscope#adc-data_mode-in-hdl).

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad469x/ad4696_local_iioscope_fft_with_markers.png" width="900" hspace="40"/><br>

### Run the Example Applications

The LibIIO library API enables access to the converter data from C code, Python code, or MATLAB. A small sample of C and Python codes are provided for the reader and can be run natively on the DataStorm DAQ.

#### Review the Python source code

- Open the Terminal. Double click on the 'Terminal Emulator' icon on the Desktop

        $ cd examples/python-examples
        $ thunar

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad7768-1/ad7768-1_python_local_terminal_emulator_1.png" width="600" hspace="40"/><br>

- Review the Python source code

        - Double click on the file ad469x-fmcz.py to review in the text editor
        - Select your preferred channel to obtain readings from that specific channel
        - Select your preferred data read mode using ADC_MODE constant. It is set to "Staggered Mode" by default.

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad469x/ad469x_local_python_file_explorer.png" width="900" hspace="40"/><br>

- Run the Python source code

        $ python3 ad469x-fmcz.py

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad469x/ad469x_local_python_terminal_output.png" width="600" hspace="40"/><br>

This capture shows a signal source of 10 kHz with harmonic components in Staggered Mode and [only Channel 0 enabled](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD469x-configuration-from-IIOscope#adc-data_mode-in-hdl).

_**NOTE**: The following image shows the output data from Channel 0 of the 16 available channels in AD469x. The outputs from other channels can be obtained in a similar method by defining the relevant channel number in the given source code._
<br>

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad469x/ad469x_local_python_waveform_output.png" width="600" hspace="40"/><br>

#### Review the C source code

- Open the Terminal. Double click on the 'Terminal Emulator' icon on the Desktop

        $ cd examples/c-examples
        $ thunar

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad7768-1/ad7768-1_c_local_terminal_emulator_1.png" width="600" hspace="40"/><br>

- Review the C source code

        - Double click on the file ad4696-iiostream.c to review in the text editor
        - Select your preferred data read mode using MODE_REG_VAL constant. It is set to "Staggered Mode" by default. 
        - Select your preferred channel in the CHANNEL_NUMBER constant to obtain readings from that specific channel

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad469x/ad469x_local_c_file_explorer.png" width="900" hspace="40"/><br>

- Compile the C source code (Use -liio flag to dynamically link the LibIIO libraries)

        $ gcc ad4696-iiostream.c -o ad4696-iiostream -liio

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad469x/ad469x_local_c_compile.png" width="600" hspace="40"/><br>

- Run the C executable using sudo permissions. The password is **analog**.

        $ sudo ./ad4696-iiostream

_**NOTE**: The following image shows the output data from Channel 0 of the 16 available channels in AD469x. The outputs from other channels can be obtained in a similar method by defining the relevant channel number in the given source code._
<br>

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad469x/ad469x_local_c_output.png" width="600" hspace="40"/><br>

### Shutting down the demo

* Power down the target. Launch a Root Terminal by double clicking on the root terminal icon. Type the following  
  
        $ poweroff  

* Wait 30 seconds and then you can safely power down the DataStorm DAQ

***

__[Return to AD469x Quick Start Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD469x-Platform-Quick-Start-Guide)__
<br>

[EVAL-AD4696]: <https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/eval-ad4696.html>
[TEI0022 Development Board]: <https://www.arrow.com/en/products/datastormdaq/trenz-electronic-gmbh>

[BNC male to SMB Female]: <https://www.amazon.com/DHT-Electronics-coaxial-assembly-female/dp/B00CSBL4PY/ref=sr_1_6?dchild=1&keywords=bnc+male+to+smb+female&qid=1630694557&sr=8-6>
[Digilent WaveForms]: <https://digilent.com/shop/software/digilent-waveforms/>
[Analog Discovery 2]: <https://digilent.com/shop/analog-discovery-2-100ms-s-usb-oscilloscope-logic-analyzer-and-variable-power-supply/>
[Discovery BNC adapter board]: <https://digilent.com/shop/bnc-adapter-for-analog-discovery/>
[this link]: <https://github.com/ArrowElectronics/data-storm-daq/wiki/AD469x-configuration-from-IIOscope>
[link]: <https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/eval-ad4696.html>