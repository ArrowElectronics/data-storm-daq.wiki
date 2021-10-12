In addition to the DataStorm DAQ development kit running in standalone mode, it can also run while connected to computer remotely via an Ethernet cable.

### Configuration for remote IIO Oscilloscope access via ethernet

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad738x/ad738x_platform_Digilent_Ext.png" width="900"/>

The AD738x&reg; Evaluation Platform in this configuration is comprised of the following components:

* Analog Devices [EVAL-AD7380FMCZ] or [EVAL-AD7381FMCZ] data converter board
* DataStorm DAQ (Trenz Intel Cyclone V SoC [TEI0022 Development Board]) (includes 12VDC power supply)
* Computer with IIO Oscilloscope installed
* Ethernet Cable
* Micro USB cable
* Digilent [Analog Discovery 2] Signal Generator with dual outputs 
* Digilent [Discovery BNC adapter board]
* Two (2) [BNC male to SMB Female] Cable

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
   - Insert the Micro SD card into the SD card slot
   - Insert the EVAL-AD738xFMCZ FMC connector into the FMC mating connector on the DataStorm DAQ board
   - Attach PC via ethernet cable
   - Attach the Micro USB cable
   - Connect the Signal Generator to the EVAL-AD738xFMCZ SMA connectors (channel 0)
   - Ensure that Jumper LK4 is on position 3,4 for setting external reference to +3.3V, Jumper LK3 is in position 1,2 to to get +12V from FMC on the EVAL-AD738xFMCZ board, Jumper LK5 is in position 3,4 to get onboard vlogic supply on AD738x.Ensure Jumper LK1 & LK2 is in position 1,2.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad738x/source_jumpers.png" hspace="20" width="300" />
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad738x/source_jumpers1.png" hspace="20" width="350" />

   - Connect the power supply to the DataStorm DAQ
   - Plug the AC-DC adapter into an AC outlet

### Signal Source

The AD738x requires a Differential signal from a signal source. AD738x accepts input voltage from GND to VCC centered around VCM=(GND-Vref)/2, and differential input full voltage swing equal to Vref, above which ADC conversion will saturate. The AD738x, in its default configuration, is setup with Vcc equal to +3.3V. Vref can be set to +2.5V / +3.3v from onboard supply(jumper LK4) or through internal Vref. Here Vref set to +3.3V external so AD738x requires the input signal to be centered around VCM equal to (Vref/2 i.e +3.3V/2) which can be externally given through VCM input on EVAL-AD738xFMCZ. Connect the Differential signal source to AinA+ and AinA- input of AD738x. Give external noise free variable VCM supply to VCM input & adjust it in range 1V to 2V for better output in FFT plot. A single ended signal generator with 2 outputs can be used to generate the differential signals driving the AD738x inputs by setting second output to track first output in inverted mode on a signal generator.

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

### Software for remote IIO Oscilloscope access via ethernet

There are a few software components that need to be installed in order to run this demo successfully:

1. [IIO Oscilloscope&trade;](#launch-iio-oscilloscope)
2. A SW terminal like [Tera Term VT](https://osdn.net/projects/ttssh2/releases/)  or [Putty](https://www.putty.org/) 

#### IIO Oscilloscope&trade;

IIO Oscilloscope&trade; is a tool developed by Analog Devices. It can be downloaded for Windows or Linux from this web site: 
https://github.com/analogdevicesinc/iio-oscilloscope/releases (Download and install v0.13)

### Define the host PC IP address

A wired ethernet point-to-point connection between the host PC and the embedded target is required. __[Use this link for instructions on how to assign a static IP address](https://stevessmarthomeguide.com/setting-up-static-ip-address-windows-10/)__ to the host Ethernet adapter. Set the following values

* IP address : 192.168.0.1

* Subnet mask : 255.255.255.0

* No entries required for the other fields

### Connect to the target terminal

* A wired Micro USB serial port connection between the host PC and the embedded target is required
* Launch a linux terminal (like _Tera Term VT_ or _Putty_) and connect using __serial port__
* Select __115200__ baud
* __[Select the appropriate target COM port](https://superuser.com/questions/1059447/how-to-check-com-ports-in-windows-10)__

### Define the target IP address

Type the following at the terminal prompt to set the target IP address

* $ ifconfig eth0 192.168.0.2 up 

### Launch IIO Oscilloscope

___Note:___ IIO Oscilloscope creates a .osc_profile.ini file in the Users/UserName/Appdata/Local directory. The next time IIO Oscilloscope is opened, the existence of this file delays connection to the target. It is recommended to delete the .osc_profile.ini (if it exists) prior to launching IIO Oscilloscope.

### Connect to the target

* Select the Discoverable/Scan option and click the ___Refresh___ button..
* A successful connection results in discovery of the IIO devices. Press OK to continue. 

_Note: The snapshot demo images are based on AD7380, But similarly it can be applicable for other AD738x platforms._

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad738x/settings_ad738x_remote.png" width="400" hspace="40"/><br>

### Enable voltage0 ADC channel

Select a Plot Channel to be displayed in IIO Oscilloscope. Click on the check box in the Plot Channel window adjacent to voltage0. Right click on ad7380 in the Plot Channels window. Select voltage0 and rising edge as the trigger parameters.

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad738x/iio_enable_voltage0_trigger_ad738x_remote.png" width="700" hspace="40"/><br>

### Capture Time Domain Signals

Press the Capture / Stop button to begin the capture process.

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad738x/iio_time_capture_ad738x_remote.png" width="900" hspace="40"/><br>

### Capture Frequency Domain Signals with Frequency Markers enabled

Change the capture mode to Frequency Domain. Select an FFT Size and Average. Press the Capture / Stop button to begin the capture process.

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad738x/iio_freq_capture_ad738x_remote.png" width="900" hspace="40"/><br>

Right click in the _IIO Oscilloscope_ plot area. Select Single Tone markers. Press the Capture / Stop button to begin the capture process with markers.

Note the information in the Marker window. This capture shows a signal source of 100 kHz with harmonic components.

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad738x/iio_freq_capture_w_markers_ad738x_remote.png" width="900" hspace="40"/><br>

### Software for the Python demonstration

There are a few software components that need to be installed in order to run this demonstration successfully:

#### Install Python 3.7 (on Windows platform only)

- Download [Python 3.7  ](https://www.python.org/ftp/python/3.7.9/python-3.7.9-amd64.exe) and run the installer

- A typical installation location will be C:\Users\username\AppData\Local\Programs\Python

- [Edit the Windows System PATH environment variable](https://datatofish.com/add-python-to-windows-path/) to add the path to the Python directory

- Edit the Windows System PATH environment variable to add the path to the Python\Scripts directory

#### Install PIP

- For Linux platforms, use the relevant package managers to install python3 pip packages. For Debian-based distributions, follow [this](https://www.geeksforgeeks.org/how-to-install-pip-in-linux/) tutorial to install the same.
- For Windows platforms, use the [following instructions](https://phoenixnap.com/kb/install-pip-windows) to install PIP

#### Install LibIIO - API library for IIO

- For Linux platforms, follow [this](https://wiki.analog.com/resources/tools-software/linux-software/libiio) tutorial to directly install LibIIO dependencies on the host machine.
- For Windows platforms, download and run the LibIIO installer from the GitHub releases page [here](https://github.com/analogdevicesinc/libiio/releases/tag/v0.21)
 
#### Install PyADI-IIO and matplotlib 

- Open a CMD shell. 

        > pip install pyadi-iio
        > python -m pip install -U matplotlib

_Note: The snapshot demo images are based on AD7380, But similarly it can be applicable for other AD738x platforms._

#### Download Python source code

- Download the [python source code](https://github.com/ArrowElectronics/pyadi-iio/blob/2021_R1/examples/ad7380fmcz.py) from the github repository

- Run the Python source code. Open a CMD shell

        $ python3 ad7380fmcz.py

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad738x/ad738x_python_example_remote_terminal.png" width="500" hspace="40"/><br>

This capture shows a signal source of 100 kHz with harmonic components.

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad738x/ad738x_python_example_remote_output.png" width="500" hspace="40"/><br>

### Software for the C demonstration

There are a few software components that need to be installed in order to run this demonstration successfully:

#### Install GCC

- For Windows machines, follow [these](https://preshing.com/20141108/how-to-install-the-latest-gcc-on-windows/) instructions to install GCC on your windows machine
- For Linux machines, run the relevant commands depending on distribution to install GCC and its related dependencies

#### Install LibIIO - API library for IIO

- For Linux platforms, follow [this](https://wiki.analog.com/resources/tools-software/linux-software/libiio) tutorial to directly install LibIIO dependencies on the host machine.
- For Windows platforms, download and run the LibIIO installer from the GitHub releases page [here](https://github.com/analogdevicesinc/libiio/releases/tag/v0.21)

_Note: The snapshot demo images are based on AD7380, But similarly it can be applicable for other AD738x platforms._

#### Run the C programs
- Download the [C source code](https://github.com/ArrowElectronics/libiio/blob/2021_R1/examples/ad7380-iiostream.c) from the github repository

- Compile the C source code (Use -liio flag to dynamically link the LibIIO libraries)

        $ gcc ad7380-iiostream.c -o ad7380-iiostream -liio

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad738x/ad738x_c_example_remote_compile.png" width="800" hspace="40"/><br>

- Run the C executable (use your relevant target IP address here)

        $ ./ad7380-iiostream ip:192.168.0.2

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad738x/ad738x_c_example_remote_output.png" width="800" hspace="40"/><br>

### Software for the MATLAB demonstration

**NOTE**: This demonstration requires a licensed version of MATLAB and Simulink along with the Communication Toolbox installed.

There are a few software components that need to be installed in order to run this demonstration successfully:

#### Install MATLAB

- Follow [these](https://in.mathworks.com/help/install/ug/install-products-with-internet-connection.html) instructions to install MATLAB and Simulink
- Use Add-On Manager to install [Communication Toolbox](https://www.mathworks.com/products/communications.html) in MATLAB

#### Install LibIIO - API library for IIO

- Download and run the LibIIO installer from the GitHub releases page [here](https://github.com/analogdevicesinc/libiio/releases/tag/v0.21)

_Note: The snapshot demo images are based on AD7380, But similarly it can be applicable for other AD738x platforms._

### Run MATLAB
- Download the [MATLAB source](https://github.com/ArrowElectronics/libiio-matlab/tree/2021_R1/examples/ad7380) from the github repository

- Open the Simulink model DAQ738x.slx file

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad738x/ad738x_remote_matlab_simulink.png" width="600" hspace="40"/><br>

- Double click on the system object block of ad738x. Set your relevant target IP Address in the "IP Address".

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad738x/ad738x_remote_matlab_sysobject.png" width="600" hspace="40"/><br>

- Set your preferred stop time and run the simulation to see waveforms. 

**NOTE:** Channels are arranged top-down with channel 0 on top and channel 1 on the bottom.

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad738x/ad738x_remote_matlab_timescope.png" width="600" hspace="40"/><br>

This capture shows a signal source of 100 kHz in Channel 0 with harmonic components.

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad738x/ad738x_remote_matlab_fft.png" width="600" hspace="40"/><br>

### Shutting down the demo

* Power down the target. Type the following at the terminal prompt  
  
        $ poweroff  

* Wait until the linux terminal shows

        $ reboot : System Halted

* Close out IIO Oscilloscope and all associated windows  


***

__[Return to AD738x Quick Start Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD738x-Platform-Quick-Start-Guide)__

[EVAL-AD7380FMCZ]: <https://www.arrow.com/en/products/eval-ad7380fmcz/analog-devices>
[EVAL-AD7381FMCZ]: <https://www.arrow.com/en/products/eval-ad7381fmcz/analog-devices>
[TEI0022 Development Board]: <https://www.arrow.com/en/products/datastormdaq/trenz-electronic-gmbh>
[BNC male to SMB Female]: <https://www.amazon.com/DHT-Electronics-coaxial-assembly-female/dp/B00CSBL4PY/ref=sr_1_6?dchild=1&keywords=bnc+male+to+smb+female&qid=1630694557&sr=8-6>
[Digilent WaveForms]: <https://digilent.com/shop/software/digilent-waveforms/>
[Analog Discovery 2]: <https://digilent.com/shop/analog-discovery-2-100ms-s-usb-oscilloscope-logic-analyzer-and-variable-power-supply/>
[Discovery BNC adapter board]: <https://digilent.com/shop/bnc-adapter-for-analog-discovery/>
