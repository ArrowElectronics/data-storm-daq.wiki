The DataStorm DAQ development kit is designed to run as a standalone desktop computer. Connect a keyboard, mouse and HDMI display to operate in this mode.

### Configuration for local IIO Oscilloscope access

The DataStorm DAQ development kit is designed to run as a standalone desktop computer. Connect a keyboard, mouse and HDMI display to operate in this mode.
<br>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/adrv9002/adrv9002_platform_loopback.png" width="1000" hspace="40"/>

The ADRV9002 Evaluation Platform in this configuration is comprised of the following components:
* Analog Devices [EVAL-ADRV9002NP/W1/PCBZ] data converter board
* Trenz Intel&reg; Cyclone&reg; V SoC [TEI0022 Development Board] (includes 12VDC power supply) 
* Two (2) [RG316 SMA RF Cables]
* Monitor with HDMI input
* HDMI cable
* Keyboard and Mouse with USB connectors

### Assemble the Hardware

Follow the steps in the order shown below.

1. Insert the EVAL-ADRV9002NP/W1/PCBZ FMC connector into the FMC mating connector on the Trenz TEI0022 board
2. Attach the monitor to the TEI0022 using an HDMI cable
3. Attach the keyboard and mouse to the TEI0022 using any of the 4 USB ports
4. Connect the RG316 RF Cables between RX2A_IN and RX2_OUT SMA connectors
5. Connect the RG316 RF Cables between RX1A_IN and RX1_OUT SMA connectors

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/adrv9002/ADRV9002_loopback.png" width="300" hspace="40"/>

6. Connect the power supply to the TEI0022
7. Plug the AC-DC adapter into an AC outlet

### Signal Source

A signal generator with 2 outputs is used to generate the differential signals driving the ADRV9002 inputs.

* Set up the first channel to generate the desired signal
* Set up the second channel for tracking the first channel
* Set up the Second channel for signal inversion.

## Run the demonstration standalone

Power up the unit using [this](https://github.com/ArrowElectronics/data-storm-daq/wiki/Install-Required-Hardware-(ADRV9002)#configuration-for-local-iio-oscilloscope-access) hardware configuration. Wait approximately 60 seconds for the unit to be fully functional.

_IIO Oscilloscope_ will be automatically launched on the system desktop. No configuration is required.

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/images/boot_default.png" width="700" hspace="40"/><br>

### Enable voltage0 ADC channel

Select a Plot Channel to be displayed in _IIO Oscilloscope_. Click on the check box in the Plot Channel window adjacent to voltage0

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/images/iio_enable_voltage0.png" width="700" hspace="40"/><br>

### Capture Time Domain Signals

Press the Capture / Stop button to begin the capture process.

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/images/time_domain_100khz.png" width="700" hspace="40"/><br>

### Capture Frequency Domain Signals with Frequency Markers enabled

Change the capture mode to Frequency Domain. Select an FFT Size and Average. Press the Capture / Stop button to begin the capture process.

Right click in the _IIO Oscilloscope_ plot area. Select a marker option. Press the Capture / Stop button to begin the capture process with markers.

Note the information in the Marker window. This capture shows a signal source of 100 khz with harmonic components.

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/images/fre_domain_100khz.png" width="700" hspace="40"/><br>

### Shutting down the demo

* Power down the target. Launch a Root Terminal. Type the following  
  
        $ poweroff  

* Wait 30 seconds and then you can safely power down the DataStorm DAQ

***

__[Return to ADRV9002 Quick Start Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/ADRV9002-Platform-Quick-Start-Guide)__


[EVAL-ADRV9002NP/W1/PCBZ]: <https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/eval-adrv9002.html#eb-overview>
[TEI0022 Development Board]: <https://github.com/ArrowElectronics/data-storm-daq/wiki/Developr-Resources>
[RG316 SMA RF Cables]: <https://www.arrow.com/en/products/135101-01-m0.25/amphenol-rf>