The DataStorm DAQ development kit is designed to run as a standalone desktop computer. Connect a keyboard, mouse and HDMI display to operate in this mode.

## Configuration for local IIO Oscilloscope access
<br><br>
The DataStorm DAQ development kit is designed to run as a standalone desktop computer. Connect a keyboard, mouse and HDMI display to operate in this mode.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad7768/ad7768_platform_Int.png" width="1000" hspace="40"/>

The AD7768 Evaluation Platform in this configuration is comprised of the following components:
* Analog Devices [EVAL-AD7768FMCZ] data converter board
* Trenz Intel&reg; Cyclone&reg; V SoC [TEI0022 Development Board] (includes 12VDC power supply) 
* Signal Generator with dual outputs capable of channel tracking and inversion for differential outputs
* Two (2) [BNC to SMA] Cables
* Monitor with HDMI input
* HDMI cable
* Keyboard and Mouse with USB connectors


### Assemble the Hardware

Follow the steps in the order shown below.

* Insert the Micro SD card into the SD card slot
* Insert the EVAL-AD7768FMCZ FMC connector into the FMC mating connector on the Trenz TEI0022 board
* Attach the monitor to the TEI0022 using an HDMI cable
* Attach the keyboard and mouse to the TEI0022 using any of the 4 USB ports
* Connect the Signal Generator to the EVAL-AD7768FMCZ SMA connectors
* Ensure that Jumper LK1 is in position B and LK2 is in position A on the EVAL-AD7768 board, for it to be powered via the FMC connector

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad7768/power_source_jumpers.png" hspace="20" width="300" />

* Connect the power supply to the TEI0022
* Plug the AC-DC adapter into an AC outlet

## Signal Source

A signal generator with 2 outputs is used to generate the differential signals driving the AD7768 inputs. The AD7768 expects the input signals to swing between AVSS and AVDD1. However, the EVAL-AD7768FMCZ board is set up to use the ADA4896 buffers which offset the inputs by __VCOM__. __VCOM__ starts out as an output __(VCM_OUT)__ from the AD7768 at (AVDD1-AVSS)/2 and goes through select jumpers (0 ohm resistors) SL19 and SL15, and unity gain voltage follower as seen below. This means that the user is expected to provide a true differential input centered at AVSS, and the VCOM takes care of shifting it up.

By default, SL19 and SL15 are set to position A.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad7768/ad7768_vcom.png" hspace="40" width="800" />

* Set up the first channel to generate the desired signal
* Set up the second channel for tracking the first channel
* Set up the Second channel for signal inversion.

## Run the demonstration standalone

Power up the unit using [this](https://github.com/ArrowElectronics/data-storm-daq/wiki/Install-Required-Hardware-(AD40xx)#configuration-for-local-iio-oscilloscope-access) hardware configuration. Wait approximately 60 seconds for the unit to be fully functional.

_IIO Oscilloscope_ will be automatically launched on the system desktop. No configuration is required.

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/images/boot_default_ad7768.png" width="700" hspace="40"/><br>

### Enable voltage0 ADC channel

Select a Plot Channel to be displayed in _IIO Oscilloscope_. Click on the check box in the Plot Channel window adjacent to voltage0. Right click on axi-ad7768-adc in the Plot Channels window. Select voltage0 and rising edge as the trigger parameters. 

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/images/iio_enable_voltage0_trigger_ad7768.png" width="700" hspace="40"/><br>

### Capture Time Domain Signals

Select an appropriate number of Time Domain samples in the Plot Type window. Press the Capture / Stop button to begin the capture process.

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/images/iio_time_capture_ad7768.png" width="700" hspace="40"/><br>

### Capture Frequency Domain Signals with Frequency Markers enabled

Change the capture mode to Frequency Domain. Select an FFT Size and Average. Press the Capture / Stop button to begin the capture process.

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/images/iio_freq_capture_ad7768.png" width="700" hspace="40"/><br>

Right click in the _IIO Oscilloscope_ plot area. Select Single Tone markers. Press the Capture / Stop button to begin the capture process with markers.

Note the information in the Marker window. This capture shows a signal source of 10 khz with harmonic components.

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/images/iio_freq_capture_w_markers_ad7768.png" width="700" hspace="40"/><br>

### Run the Python script

The LibIIO library API enables access to the converter data from C code, Python code, or Matlab. A small sample of Python code is provided for the reader and can be run natively on the DataStorm DAQ.

#### Review the Python source code

- Open a Terminal Emulator. Double click on the 'Terminal Emulator' icon on the Desktop

        $ cd examples
        $ thunar

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/images/python_terminal_emulator1.png" width="400" hspace="40"/><br>

- Review the Python source code

        Double click on the file ad7768evb.py to review in the text editor

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/images/python_file_manager.png" width="400" hspace="40"/><br>

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/images/python_source_code.png" width="400" hspace="40"/><br>

- Run the Python source code

        $ python3 ad7768evb.py

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/images/python_run_snapshot.png" width="500" hspace="40"/><br>

### Shutting down the demo

* Power down the target. Launch a Root Terminal. Type the following  
  
        $ poweroff  

* Wait 30 seconds and then you can safely power down the DataStorm DAQ

***

__[Return to AD7768 Quick Start Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7768-Platform-Quick-Start-Guide)__

[EVAL-AD7768FMCZ]: <https://www.arrow.com/en/products/search?cat=&q=EVAL-AD7768FMCZ&r=true>
[TEI0022 Development Board]: <https://github.com/ArrowElectronics/data-storm-daq/wiki/Developr-Resources>

[BNC to SMA]: <https://www.arrow.com/en/products/245101-04-m0.50/amphenol-rf>

