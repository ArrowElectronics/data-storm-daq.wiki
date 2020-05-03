## Run the Demonstration

# Table of Contents

1. [Run the demonstration locally](#run-the-demonstration-locally)
2. [Run the demonstration via ethernet](#run-the-demonstration-via-ethernet)

## Run the demonstration locally

Power up the unit using [this](https://github.com/ArrowElectronics/data-storm-daq/wiki/Install-Required-Hardware-(AD40xx)#configuration-for-local-iio-oscilloscope-access) hardware configuration. Wait approximately 60 seconds for the unit to be fully functional.

_IIO Oscilloscope&trade;_ will be automatically launched on the system desktop. No configuration is required.

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/images/boot_default.png" width="700" hspace="40"/><br>

### Enable voltage0 ADC channel

Select a Plot Channel to be displayed in _IIO Oscilloscope&trade;_. Click on the check box in the Plot Channel window adjacent to voltage0

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/images/iio_enable_voltage0.png" width="700" hspace="40"/><br>

### Capture Time Domain Signals

Press the Capture / Stop button to begin the capture process.

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/images/iio_time_capture.png" width="700" hspace="40"/><br>

### Capture Frequency Domain Signals

Change the capture mode to Frequency Domain. Select an FFT Size and Average. Press the Capture / Stop button to begin the capture process.

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/images/iio_freq_capture.png" width="700" hspace="40"/><br>

### Enable Frequency Markers

Right click in the _IIO Oscilloscope&trade;_ plot area. Select a marker option. Press the Capture / Stop button to begin the capture process with markers.

Note the information in the Marker window.

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/images/iio_freq_capture_w_markers.png" width="700" hspace="40"/><br>

### Shutting down the demo

* Open a Root Terminal. 

        Click on Applications Menu --> Root Terminal

* Power down the target. At the linux prompt, type  
  
        $ poweroff  

* Wait 30 seconds and then you can safely power down the DataStorm DAQ

## Run the demonstration via ethernet

### Define the host PC IP address

A wired point to point connection between the host PC and the embedded target is required. __[Use this link for instructions on how to assign a static IP address](https://stevessmarthomeguide.com/setting-up-static-ip-address-windows-10/)__ to the host Ethernet adapter. Set the following values

* IP address : 192.168.0.1

* Subnet mask : 255.255.255.0

* No entries required for the other fields

### Connect to the target terminal

* Connect the USB cable provided in the box to the __CONSOLE__ port of the baseboard (marked as such with silkscreen)
* Launch a linux terminal (like _Tera Term VT_ or _Putty_) and connect using __serial port__
* Select __115200__ baud
* __[Select the appropriate target COM port](https://superuser.com/questions/1059447/how-to-check-com-ports-in-windows-10)__

### Define the target IP address

Type the following at the terminal prompt to set the target IP address

* $ ifconfig eth0 192.168.0.2 up 

### Launch IIO Oscilloscope

___Note:___ IIO Oscilloscope creates a .osc_profile.ini file in the home directory. The next time IIO Oscilloscope is opened, the existence of this file delays connection to the target. It is recommended to delete the .osc_profile.ini (if it exists) prior to launching IIO Oscilloscope.

### Connect to the target

* Select the Remote Devices option and enter the IP address 192.168.0.2 and click the ___Refresh___ button..
* A successful connection results in discovery of the IIO devices. Press OK to continue. 

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/settings_windows.png" width="1200" hspace="40"/><br>

### Enable voltage0 ADC channel

Select a Plot Channel to be displayed in _IIO Oscilloscope&trade;_. Click on the check box in the Plot Channel window adjacent to voltage0

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/images/iio_enable_voltage0_windows.png" width="700" hspace="40"/><br>

### Capture Time Domain Signals

Press the Capture / Stop button to begin the capture process.

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/images/iio_time_capture_windows.png" width="700" hspace="40"/><br>

### Capture Frequency Domain Signals

Change the capture mode to Frequency Domain. Select an FFT Size and Average. Press the Capture / Stop button to begin the capture process.

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/images/iio_freq_capture_windows.png" width="700" hspace="40"/><br>

### Enable Frequency Markers

Right click in the _IIO Oscilloscope&trade;_ plot area. Select a marker option. Press the Capture / Stop button to begin the capture process with markers.

Note the information in the Marker window.

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/images/iio_freq_capture_w_markers_windows.png" width="700" hspace="40"/><br>

### Shutting down the demo

* Connect the USB cable provided in the box to the __CONSOLE__ port of the baseboard (marked as such with silkscreen)
* Launch a linux terminal (like _Tera Term VT_ or _Putty_) and connect using __serial port__
* Select __115200__ baud
* Power down the target. At the linux prompt, type  
  
        $ poweroff  

* Wait until the linux terminal shows

        $ reboot : System Halted

* Close out IIO Oscilloscope and all associated windows  

__[Prev- Install Required Software](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/Install-Required-Software-(ADRV9371))__

__[Return to AD40XX Quick Start Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD40xx-Platform-Quick-Start-Guide)__


<br><br>

