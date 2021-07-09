In addition to the DataStorm DAQ development kit running in standalone mode, it can also run while connected to computer remotely via an Ethernet cable.

### Configuration for remote IIO Oscilloscope access via ethernet

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/adrv9002/adrv9002_platform_loopback_ext.png" width="1000" hspace="40"/>

The ADRV9002 Evaluation Platform in this configuration is comprised of the following components:
* Analog Devices [EVAL-ADRV9002NP/W1/PCBZ] data converter board
* Trenz Intel&reg; Cyclone&reg; V SoC [TEI0022 Development Board] (includes 12VDC power supply) 
* Two (2) [RG316 SMA RF Cables]
* Computer with IIO Oscilloscope installed
* Ethernet Cable
* Micro USB cable

### Configure BOOTSEL DIP Switches

Select the SD card as the boot source for the processor. **Modify the DIP switch settings to match the image below**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/bootsel_sw.png" width="600" hspace="40"/><br>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/datastorm_daq_bootsel.png" width="400" hspace="40"/><br>

### Configure FMC_VADJ DIP Switches

The FMC_VADJ power rails provide power to the EVAL-ADRV9002NP/W1/PCBZ via the FMC interface. This is an adjustable voltage. It must be set to 1.8V. **Failure to do so can potentially cause damage** to the EVAL-ADRV9002NP/W1/PCBZ. Modify the VID_SW DIP switch settings to select 1.8V.

**Modify the DIP switch settings to match the image below**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/vid_sw.png" width="700" hspace="40"/>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/datastorm_daq_vid_1p8.png" width="400" hspace="40"/>

### Assemble the Hardware

Follow the steps in the order shown below.

1. Insert the EVAL-ADRV9002NP/W1/PCBZ FMC connector into the FMC mating connector on the Trenz TEI0022 board
2. Attach PC via ethernet cable
3. Attach the Micro USB cable
4. Connect an RG316 RF Cable between RX2A_IN and TX2_OUT SMA connectors
5. Connect an RG316 RF Cable between RX1A_IN and TX1_OUT SMA connectors

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/adrv9002/ADRV9002_loopback.png" width="300" hspace="40"/>

6. Connect the power supply to the TEI0022
7. Plug the AC-DC adapter into an AC outlet


### Software for remote IIO Oscilloscope access via ethernet

There are a few software components which need to be installed in order to run this demo successfully:

1. [IIO Oscilloscope&trade;](#iio-oscilloscope)
2. A SW terminal like [Tera Term VT](https://osdn.net/projects/ttssh2/releases/)  or [Putty](https://www.putty.org/) 

#### IIO Oscilloscope&trade;

IIO Oscilloscope&trade; is a tool developed by Analog Devices. It can be downloaded for Windows or Linux from this web site: 
https://github.com/analogdevicesinc/iio-oscilloscope/releases (Download and install v0.14)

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

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/settings_windows_adrv9001.png" width="600" hspace="40"/><br>

### Receiver / Transmitter settings

Set the Local Oscillator for the receiver and transmitter to be 2400 MHz. Set the transmitter attenuation to -24 dB.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/rx_tx_settings.png" width="600" hspace="40"/><br>

### Transmit DDS Waveforms

The IIO Oscilloscope includes _Transmit_ / _Direct Digital Synthesis_ (DDS) waveform controls. Users specify, through the GUI, a selection of waveforms to be transmitted. 

## Transmit a One CW tone

* Select the __One CW Tone__ option in the _DDS mode_ pulldown menu
* Select an appropriate frequency. 10 kHz is suitable for the 1.92 MSPS sample rate.
* Select a _Scale_ of **-18 dB** (default)
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/one_cw_tone_adrv9001.png" width="400" hspace="40"/>

## View the waveform

View the wave in the time domain:

* Switch to the _Plot_ window. Add a Plot window if necessary. __File --> New Plot__
* In the _Plot Channels_ section select __voltage0_i__ and __voltage0_q__
* In the _Plot Type_ section select the __Time Domain__ mode
* Press the __Capture / Stop__ button for a continuous waveform. Press the __Single Shot capture__ to obtain a snapshot.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/one_cw_tone_capture_adrv9001.png" width="800" hspace="40"/><br>

View the wave in the frequency domain:

* In the _Plot Type_ section select the __Frequency Domain__ mode.
* Select a __16384 FFT Size__ and set Average to __10__.
* Press the __Capture / Stop__ button for a continuous display of the spectrum.
* Right click in the display plot and select __Peak Markers__  
_(Note that your peak marker values may differ from those shown in the image.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/one_cw_tone_fft_capture_adrv9001.png" width="800" hspace="40"/>

## Transmit Two CW tones

* Select the __Two CW Tones__ option in the _DDS mode_ pulldown menu
* Select appropriate frequencies. __10__ and __30 kHz__ are suitable choices.
* Select a Scale of **-18 dB** (default)
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/two_cw_tones_adrv9001.png" width="400" hspace="40"/>

## View the waveform

View the wave in the time domain:

* Switch to the _Plot_ window. Add a Plot window if necessary. __File --> New Plot__
* In the _Plot Channels_ section select __voltage0_i__ and __voltage_q__
* In the _Plot Type_ section select the __Time Domain__ mode
* Press the __Capture / Stop__ button for a continuous waveform. Press the __Single Shot__ capture to obtain a snapshot.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/two_cw_tones_capture_adrv9001.png" width="800"  hspace="40"/>

View the wave in the frequency domain:

* In the _Plot Type_ section select the __Frequency Domain__ mode.
* Select a __16384 FFT Size__ and set _Average_ to __10__.
* Press the __Capture / Stop__ button for a continuous display of the spectrum.
* Right click in the display plot and select __Peak Markers__
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/two_cw_tones_fft_capture_adrv9001.png" width="800" hspace="40"/>

## Transmit Complex waveforms

* Select the __DAC Buffer Output__ option in the _DDS mode_ pulldown menu
* Select __qam16_20M__ waveform
* Select DAC Channels __voltage0__ and __voltage1__

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dac_buffer_output_adrv9001.png" width="400" hspace="40"/>

View the wave in the frequency domain:

* In the _Plot Type_ section select the __Frequency Domain__ mode.
* Select a __4096 FFT Size__ and set _Average_ to __10__.
* Press the __Capture / Stop__ button for a continuous display of the spectrum.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/qam16_20M_fft_capture_adrv9001.png" width="800" hspace="40"/>

Change the file selection to __LTE20__

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/lte20_fft_capture_adrv9001.png" width="800" hspace="40"/>

Change the file selection to __Tx_20MHz_245.76Msps_PeakScaling3.0dBFS_ETM1.1_PAR7.5db_Offset0MHz_4Carrier__

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/4carrier_fft_capture_adrv9001.png" width="800"  hspace="40"/>

### Shutting down the demo

* Power down the target. Type the following at the terminal prompt  
  
        $ poweroff  

* Wait until the linux terminal shows

        $ reboot : System Halted

* Close out IIO Oscilloscope and all associated windows  

***

__[Return to ADRV9002 Quick Start Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/ADRV9002-Platform-Quick-Start-Guide)__


[EVAL-ADRV9002NP/W1/PCBZ]: <https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/eval-adrv9002.html#eb-overview>
[TEI0022 Development Board]: <https://www.arrow.com/en/products/datastormdaq/trenz-electronic-gmbh>
[RG316 SMA RF Cables]: <https://www.arrow.com/en/products/135101-01-m0.25/amphenol-rf>
