## Run the Demonstration

# Table of Contents

1. [Signal source](#signal-source)
2. [Run the demonstration locally](#run-the-demonstration-locally)
3. [Run the demonstration via ethernet](#run-the-demonstration-via-ethernet)

## Signal Source

AD469x is sixteen channel multiplexed ADC, but on EVAL-AD469x-FMCZ has only two channel viz ch0 and ch1 is available to give a external signal source. rest of the channel from ch2 to ch15 is given a onboard fixed dc supply.For details refer product [link]. For channel ch0 and ch1 expects a differential signal but chx(-) channel is effectively grounded on EVAL-AD469x-FMCZ. So EVAL-AD469x-FMCZ ch0 and ch1 requires a signal within range of 0V to Vref i.e 5V , negative supply signal need to be bias or offset to make in range of 0-5V signal.

## Run the demonstration standalone

Power up the unit using [this](https://github.com/ArrowElectronics/data-storm-daq/wiki/Install-Required-Hardware-(AD469x)#configuration-for-local-iio-oscilloscope-access) hardware configuration. Wait approximately 60 seconds for the unit to be fully functional.

_IIO Oscilloscope_ will be automatically launched on the system desktop. For configuration using other feature of AD469x follow [this link].

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad469x/ad4696_local_iioscope.png" width="700" hspace="40"/><br>

### Enable voltage0 ADC channel

Select a Plot Channel to be displayed in _IIO Oscilloscope_. Click on the check box in the Plot Channel window adjacent to voltage0. Right click on axi-AD469x-adc in the Plot Channels window. Select voltage0 and rising edge as the trigger parameters. 

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad469x/ad4696_local_iioscope_chan_select.png" width="700" hspace="40"/><br>

### Capture Time Domain Signals

Select an appropriate number of Time Domain samples in the Plot Type window. Press the Capture / Stop button to begin the capture process.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad469x/ad4696_local_iioscope_time_scope.png" width="900" hspace="40"/><br>

### Capture Frequency Domain Signals with Frequency Markers enabled

Change the capture mode to Frequency Domain. Select an FFT Size and Average. Press the Capture / Stop button to begin the capture process.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad469x/ad4696_local_iioscope_fft_no_markers.png" width="900" hspace="40"/><br>

Right click in the _IIO Oscilloscope_ plot area. Select Single Tone markers. Press the Capture / Stop button to begin the capture process with markers.

Note the information in the Marker window. This capture shows a signal source of 70 kHz with harmonic components.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad469x/ad4696_local_iioscope_fft_with_markers.png" width="900" hspace="40"/><br>


## Run the demonstration via ethernet

### Define the target IP address

Type the following at the terminal prompt to set the target IP address

* $ ifconfig eth0 192.168.0.2 up 

### Launch IIO Oscilloscope

___Note:___ IIO Oscilloscope creates a .osc_profile.ini file in the Users/UserName/Appdata/Local directory. The next time IIO Oscilloscope is opened, the existence of this file delays connection to the target. It is recommended to delete the .osc_profile.ini (if it exists) prior to launching IIO Oscilloscope.

### Connect to the target

* Select the Discoverable/Scan option and click the ___Refresh___ button..
* A successful connection results in discovery of the IIO devices. Press OK to continue. 

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad469x/ad4696_remote_iioscope.png" width="400" hspace="40"/><br>

### Enable voltage0 ADC channel

Select a Plot Channel to be displayed in IIO Oscilloscope. Click on the check box in the Plot Channel window adjacent to voltage0. Right click on axi-AD469x-adc in the Plot Channels window. Select voltage0 and rising edge as the trigger parameters.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad469x/ad4696_remote_iioscope_trigger.png" width="700" hspace="40"/><br>

### Capture Time Domain Signals

Press the Capture / Stop button to begin the capture process.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad469x/ad4696_remote_iioscope_time_domain.png" width="900" hspace="40"/><br>

### Capture Frequency Domain Signals with Frequency Markers enabled

Change the capture mode to Frequency Domain. Select an FFT Size and Average. Press the Capture / Stop button to begin the capture process.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad469x/ad4696_remote_iioscope_fft_no_markers.png" width="900" hspace="40"/><br>

Right click in the _IIO Oscilloscope_ plot area. Select Single Tone markers. Press the Capture / Stop button to begin the capture process with markers.

Note the information in the Marker window. This capture shows a signal source of 13 kHz with harmonic components.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad469x/ad4696_remote_iioscope_fft_with_markers.png" width="900" hspace="40"/><br>

### Shutting down the demo

* Power down the target. Type the following at the terminal prompt  
  
        $ poweroff  

* Wait until the linux terminal shows

        $ reboot : System Halted

* Close out IIO Oscilloscope and all associated windows  

*** 

__[Prev- Install Required Software](https://github.com/ArrowElectronics/data-storm-daq/wiki/Install-Required-Software-(AD469x))__

__[Return to AD469x Quick Start Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD469x-Platform-Quick-Start-Guide)__


<br><br>

