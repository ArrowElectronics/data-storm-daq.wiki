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

### Run the time based capture

## Run the demonstration via ethernet

### Define the host PC IP address

A wired point to point connection between the host PC and the embedded target is required. Use the DHCP server utility to setup the host and target IP addresses. The target should be powered up for at least 30 seconds before the DHCP server utility is launched.

* Find the ___dhcp_server___ folder which contains the DHCP Server,
* Right-click the ___JESD204B\_Demo.bat___ file and select __Run As Administrator__ and agree to let it run (click _Yes_),
* Follow the instructions in the DHCP server command window until you arrive to the screen below and select the option that represents the appropriate Ethernet controller. In the example below option _2_ is the correct choice:

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/raw/master/images/ethernet_connection.png" width="500" hspace="40"/><br>
* Wait until it starts listening

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/raw/master/images/ethernet_listening.png" width="500" hspace="40"/><br>
* IP address is allocated to the target

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/raw/master/images/ethernet_allocated.png" width="500" hspace="40"/>

<br />
<br />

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

### Run the time based capture
  

__[Prev- Install Required Software](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/Install-Required-Software-(ADRV9371))__

__[Return to AD40XX Quick Start Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD40xx-Platform-Quick-Start-Guide)__


<br><br>

