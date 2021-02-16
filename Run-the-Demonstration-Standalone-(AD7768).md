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

1. Insert the EVAL-AD7768FMCZ FMC connector into the FMC mating connector on the Trenz TEI0022 board
2. Attach the monitor to the TEI0022 using an HDMI cable
3. Attach the keyboard and mouse to the TEI0022 using any of the 4 USB ports
3. Connect the Signal Generator to the EVAL-AD7768FMCZ SMA connectors
4. Connect the power supply to the TEI0022
5. Plug the AC-DC adapter into an AC outlet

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

### Enable voltage4 ADC channel

Select a Plot Channel to be displayed in _IIO Oscilloscope_. Click on the check box in the Plot Channel window adjacent to voltage0

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/images/iio_enable_voltage4_ad7768.png" width="700" hspace="40"/><br>

### Capture Time Domain Signals

Press the Capture / Stop button to begin the capture process.

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/images/time_domain_noise_ad7768.png" width="700" hspace="40"/><br>

### Capture Frequency Domain Signals with Frequency Markers enabled

Change the capture mode to Frequency Domain. Select an FFT Size and Average. Press the Capture / Stop button to begin the capture process.

Right click in the _IIO Oscilloscope_ plot area. Select a marker option. Press the Capture / Stop button to begin the capture process with markers.

Note the information in the Marker window. This capture shows a signal source of 100 khz with harmonic components.

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/images/fre_domain_noise_ad7768.png" width="700" hspace="40"/><br>

### Shutting down the demo

* Power down the target. Launch a Root Terminal. Type the following  
  
        $ poweroff  

* Wait 30 seconds and then you can safely power down the DataStorm DAQ

***

__[Return to AD7768 Quick Start Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7768-Platform-Quick-Start-Guide)__

[EVAL-AD7768FMCZ]: <https://www.arrow.com/en/products/search?cat=&q=EVAL-AD7768FMCZ&r=true>
[TEI0022 Development Board]: <https://github.com/ArrowElectronics/data-storm-daq/wiki/Developr-Resources>

[BNC to SMA]: <https://www.arrow.com/en/products/245101-04-m0.50/amphenol-rf>

