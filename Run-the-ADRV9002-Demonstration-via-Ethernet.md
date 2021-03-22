In addition to the DataStorm DAQ development kit running in standalone mode, it can also run while connected to computer remotely via an Ethernet cable.

### Configuration for remote IIO Oscilloscope access via ethernet

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/adrv9002/adrv9002_platform_ext.png" width="1000" hspace="40"/>

The ADRV9002 Evaluation Platform in this configuration is comprised of the following components:
* Analog Devices [EVAL-ADRV9002NP/W1/PCBZ] data converter board
* Trenz Intel&reg; Cyclone&reg; V SoC [TEI0022 Development Board] (includes 12VDC power supply) 
* Signal Generator for input signal
* Optional Signal Generator for Reference Clock
* Signal Analyzer
* Two (2) [BNC to SMA] Cables
* Computer with IIO Oscilloscope installed
* Ethernet Cable
* Micro USB cable

### Assemble the Hardware

Follow the steps in the order shown below.

1. Insert the EVAL-ADRV9002NP/W1/PCBZ FMC connector into the FMC mating connector on the Trenz TEI0022 board
2. Attach PC via ethernet cable
3. Attach the Micro USB cable
3. Connect the Signal Generator to the EVAL-ADRV9002NP/W1/PCBZ SMA connectors
4. Connect the power supply to the TEI0022
5. Plug the AC-DC adapter into an AC outlet

### Signal Source

A signal generator with 2 outputs is used to generate the differential signals driving the ADRV9002 inputs.

* Set up the first channel to generate the desired signal
* Set up the second channel for tracking the first channel
* Set up the Second channel for signal inversion.

### Software for remote IIO Oscilloscope access via ethernet

There are a few software components which need to be installed in order to run this demo successfully:

1. [IIO Oscilloscope&trade;](#iio-oscilloscope)
2. A SW terminal like [Tera Term VT](https://osdn.net/projects/ttssh2/releases/)  or [Putty](https://www.putty.org/) 

#### IIO Oscilloscope&trade;

IIO Oscilloscope&trade; is a tool developed by Analog Devices. It can be downloaded for Windows or Linux from this web site: 
https://github.com/analogdevicesinc/iio-oscilloscope/releases (Download and install v0.11)

### Define the host PC IP address

A wired ethernet point to point connection between the host PC and the embedded target is required. __[Use this link for instructions on how to assign a static IP address](https://stevessmarthomeguide.com/setting-up-static-ip-address-windows-10/)__ to the host Ethernet adapter. Set the following values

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

* Select the Remote Devices option and enter the IP address 192.168.0.2 and click the ___Refresh___ button..
* A successful connection results in discovery of the IIO devices. Press OK to continue. 

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/settings_windows.png" width="1200" hspace="40"/><br>

### Enable voltage0 ADC channel

Select a Plot Channel to be displayed in _IIO Oscilloscope_. Click on the check box in the Plot Channel window adjacent to voltage0

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/images/iio_enable_voltage0_windows.png" width="700" hspace="40"/><br>

### Capture Time Domain Signals

Press the Capture / Stop button to begin the capture process.

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/images/iio_time_capture_windows.png" width="700" hspace="40"/><br>

### Capture Frequency Domain Signals

Change the capture mode to Frequency Domain. Select an FFT Size and Average. Press the Capture / Stop button to begin the capture process.

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/images/iio_freq_capture_windows.png" width="700" hspace="40"/><br>

### Enable Frequency Markers

Right click in the _IIO Oscilloscope_ plot area. Select a marker option. Press the Capture / Stop button to begin the capture process with markers.

Note the information in the Marker window.

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/images/iio_freq_capture_w_markers_windows.png" width="700" hspace="40"/><br>

### Shutting down the demo

* Power down the target. Type the following at the terminal prompt  
  
        $ poweroff  

* Wait until the linux terminal shows

        $ reboot : System Halted

* Close out IIO Oscilloscope and all associated windows  

***

__[Return to ADRV9002 Quick Start Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/ADRV9002-Platform-Quick-Start-Guide)__


[EVAL-ADRV9002NP/W1/PCBZ]: <https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/eval-adrv9002.html#eb-overview>
[TEI0022 Development Board]: <https://github.com/ArrowElectronics/data-storm-daq/wiki/Developr-Resources>
[BNC to SMA]: <https://www.arrow.com/en/products/245101-04-m0.50/amphenol-rf>

