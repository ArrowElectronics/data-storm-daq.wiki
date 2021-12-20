The DataStorm DAQ development kit can be run as a standalone desktop computer. This hardware configuration requires a keyboard, mouse, and HDMI monitor

### Configuration for local IIO Oscilloscope access

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/adrv9002/adrv9002_platform_loopback.png" width="1000"/>

The ADRV9002 Evaluation Platform in this configuration is comprised of the following components:
* Analog Devices [EVAL-ADRV9002NP/W1/PCBZ] data converter board
* DataStorm DAQ (Trenz Intel&reg; Cyclone&reg; V SoC [TEI0022 Development Board]) (includes 12VDC power supply) 
* Two (2) [RG316 SMA RF Cables]
* Monitor with HDMI input
* HDMI cable
* Keyboard and Mouse with USB connectors

### Assemble the Hardware

Follow the steps in the order shown below.

1. Insert the EVAL-ADRV9002NP/W1/PCBZ FMC connector into the FMC mating connector on the Trenz TEI0022 board
2. Attach the monitor to the TEI0022 using an HDMI cable
3. Attach the keyboard and mouse to the TEI0022 using any of the 4 USB ports
4. Connect the RG316 RF Cables between RX2A_IN and TX2_OUT SMA connectors
5. Connect the RG316 RF Cables between RX1A_IN and TX1_OUT SMA connectors

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/adrv9002/ADRV9002_loopback.png" width="300" hspace="40"/>

6. Connect the power supply to the TEI0022
7. Plug the AC-DC adapter into an AC outlet

### Configure BOOTSEL DIP Switches

Select the SD card as the boot source for the processor. **Modify the DIP switch settings to match the image below**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/bootsel_sw.png" width="600" hspace="40"/><br>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/datastorm_daq_bootsel.png" width="400" hspace="40"/><br>

### Configure FMC_VADJ DIP Switches

The FMC_VADJ power rails provide power to the EVAL-ADRV9002NP/W1/PCBZ via the FMC interface. This is an adjustable voltage. It must be set to 1.8V. **Failure to do so can potentially cause damage** to the EVAL-ADRV9002NP/W1/PCBZ. Modify the VID_SW DIP switch settings to select 1.8V.

**Modify the DIP switch settings to match the image below**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/vid_sw.png" width="700" hspace="40"/>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/datastorm_daq_vid_1p8.png" width="400" hspace="40"/>


## Run the demonstration standalone

Power up the unit and wait approximately 60 seconds for the unit to be fully functional.

Double click on the desktop icon to launch _IIO Oscilloscope_. A password will be required. It is _**analog**_

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/images/boot_default_local.png" width="700" hspace="40"/><br>

### Profile and Stream Configuration Settings

The IIO Oscilloscope includes option to configure stream and profile configurations to select the desired mode of operation for ADRV9002. Users can specify, through the GUI, the stream and profile configuration files to run on that device configuration.

ADRV9002 currently supports the following device configurations:
- [CMOS-CSSI 1-Lane](#CMOS-CSSI-1-Lane-mode)
- [CMOS-CSSI 4-Lane](#CMOS-CSSI-4-Lane-mode)

### CMOS-CSSI 1-Lane mode

- Click on the box under **Load Stream**

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/adrv9002/adrv9002_1lane_load_stream.png" width="600" hspace="40"/><br>

- Navigate to _/home/analog/configs/cmos-cssi/one_lane_ and select the _Custom_1Lane_CMOS.bin_ stream configuration file. Click on **Open**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/adrv9002/adrv9002_1lane_select_stream_file.png" width="600" hspace="40"/><br>

- Click on the box under **Load Profile**

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/adrv9002/adrv9002_1lane_load_profile_.png" width="600" hspace="40"/><br>

- Navigate to _/home/analog/configs/cmos-cssi/one_lane_ and select the _Custom_1Lane_CMOS.json_ profile configuration file. Click on **Open**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/adrv9002/adrv9002_1lane_select_profile_file.png" width="600" hspace="40"/><br>

### CMOS-CSSI 4-Lane mode

- Click on the box under **Load Stream**

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/adrv9002/adrv9002_1lane_load_stream.png" width="600" hspace="40"/><br>

- Navigate to _/home/analog/configs/cmos-cssi/four_lane_ and select the _Custom_4Lane_CMOS.bin_ stream configuration file. Click on **Open**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/adrv9002/adrv9002_4lane_select_stream_file.png" width="600" hspace="40"/><br>

- Click on the box under **Load Profile**

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/adrv9002/adrv9002_4lane_load_profile.png" width="600" hspace="40"/><br>

- Navigate to _/home/analog/configs/cmos-cssi/four_lane_ and select the _Custom_4Lane_CMOS.json_ profile configuration file. Click on **Open**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/adrv9002/adrv9002_4lane_select_profile_file.png" width="600" hspace="40"/><br>

### Receiver / Transmitter settings

Set the Local Oscillator for the receiver and transmitter to be 2400 MHz. Set the transmitter attenuation to -24 dB.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/rx_tx_settings_local.png" width="600" hspace="40"/><br>

### Transmit DDS Waveforms

The IIO Oscilloscope includes _Transmit_ / _Direct Digital Synthesis_ (DDS) waveform controls. Users specify, through the GUI, a selection of waveforms to be transmitted. 

## Transmit a One CW tone

* Select the __One CW Tone__ option in the _DDS mode_ pulldown menu
* Select an appropriate frequency. 10 kHz is suitable for the 1.92 MSPS sample rate.
* Select a _Scale_ of **-18 dB** (default)
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/one_cw_tone_adrv9001_local.png" width="400" hspace="40"/>

## View the waveform

View the wave in the time domain:

* Switch to the _Plot_ window. Add a Plot window if necessary. __File --> New Plot__
* In the _Plot Channels_ section select __voltage0_i__ and __voltage0_q__
* In the _Plot Type_ section select the __Time Domain__ mode
* Press the __Capture / Stop__ button for a continuous waveform. Press the __Single Shot capture__ to obtain a snapshot.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/one_cw_tone_capture_adrv9001_local.png" width="800" hspace="40"/><br>

View the wave in the frequency domain:

* In the _Plot Type_ section select the __Frequency Domain__ mode.
* Select a __16384 FFT Size__ and set Average to __10__.
* Press the __Capture / Stop__ button for a continuous display of the spectrum.
* Right click in the display plot and select __Peak Markers__  
_(Note that your peak marker values may differ from those shown in the image.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/one_cw_tone_fft_capture_adrv9001_local.png" width="800" hspace="40"/>

## Transmit Two CW tones

* Select the __Two CW Tones__ option in the _DDS mode_ pulldown menu
* Select appropriate frequencies. __10__ and __30 kHz__ are suitable choices.
* Select a Scale of **-18 dB** (default)
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/two_cw_tones_adrv9001_local.png" width="400" hspace="40"/>

## View the waveform

View the wave in the time domain:

* Switch to the _Plot_ window. Add a Plot window if necessary. __File --> New Plot__
* In the _Plot Channels_ section select __voltage0_i__ and __voltage_q__
* In the _Plot Type_ section select the __Time Domain__ mode
* Press the __Capture / Stop__ button for a continuous waveform. Press the __Single Shot__ capture to obtain a snapshot.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/two_cw_tones_capture_adrv9001_local.png" width="800"  hspace="40"/>

View the wave in the frequency domain:

* In the _Plot Type_ section select the __Frequency Domain__ mode.
* Select a __16384 FFT Size__ and set _Average_ to __10__.
* Press the __Capture / Stop__ button for a continuous display of the spectrum.
* Right click in the display plot and select __Peak Markers__
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/two_cw_tones_fft_capture_adrv9001_local.png" width="800" hspace="40"/>

## Transmit Complex waveforms

* Select the __DAC Buffer Output__ option in the _DDS mode_ pulldown menu
* Select __qam16_20M__ waveform
* Select DAC Channels __voltage0__ and __voltage1__

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dac_buffer_output_adrv9001_local.png" width="400" hspace="40"/>

View the wave in the frequency domain:

* In the _Plot Type_ section select the __Frequency Domain__ mode.
* Select a __4096 FFT Size__ and set _Average_ to __10__.
* Press the __Capture / Stop__ button for a continuous display of the spectrum.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/qam16_20M_fft_capture_adrv9001_local.png" width="800" hspace="40"/>

Change the file selection to __LTE20__

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/lte20_fft_capture_adrv9001_local.png" width="800" hspace="40"/>

Change the file selection to __Tx_20MHz_245.76Msps_PeakScaling3.0dBFS_ETM1.1_PAR7.5db_Offset0MHz_4Carrier__

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/4carrier_fft_capture_adrv9001_local.png" width="800"  hspace="40"/>

### Run the Example Applications

The LibIIO library API enables access to the transceiver data from C code, Python code, or MATLAB. A small sample of C and Python codes are provided for the reader and can be run natively on the DataStorm DAQ.

_**NOTE**: All examples shown below are demonstrated with an internal loopback configuration enabled on both TX channels in ADRV9002._

#### Review the Python source code

- Open a Terminal. Click on the Terminal icon on the top bar of Desktop

        $ cd examples/python-examples

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/adrv9002/adrv9002_local_python_terminal.png" width="600" hspace="40"/><br>

- Review the Python source code

        - Open the file explorer from the top bar and navigate to examples/python-examples
        - Double click on the file adrv9002_example.py to review in the text editor

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/adrv9002/adrv9002_local_python_file_explorer.png" width="1000" hspace="40"/><br>

**NOTE**: Python script, by default, runs on a DDS mode configuration. To use any other TX modes available in the FPGA, use the variable TX_DAC_MODE as shown below and set the value according the instructions provided in the code comment.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/adrv9002/adrv9002_local_python_mode_sel.png" width="600" hspace="40"/><br>

- Run the Python source code on the Terminal

        $ python3 adrv9002_example.py

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/adrv9002/adrv9002_local_python_terminal_output.png" width="600" hspace="40"/><br>

This capture shows a DDS single tone waveform with its I and Q components at a -10kHz frequency and a 0.9 scale value.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/adrv9002/adrv9002_local_python_waveform_output.png" width="600" hspace="40"/><br>

#### Review the C source code

- Open a Terminal. Click on the Terminal icon on the top bar of Desktop

        $ cd examples/c-examples

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/adrv9002/adrv9002_local_c_terminal.png" width="600" hspace="40"/><br>

- Review the C source code

        - Open the file explorer from the top bar and navigate to examples/c-examples
        - Double click on the file adrv9002-iiostream.c to review in the text editor

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/adrv9002/adrv9002_local_c_file_explorer.png" width="1000" hspace="40"/><br>

**NOTE**: C program, by default, runs on a DDS mode configuration. To use any other TX modes available in the FPGA, use the variable TX_DAC_MODE as shown below and set the value according the instructions provided in the code comment.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/adrv9002/adrv9002_local_c_mode_sel.png" width="600" hspace="40"/><br>

- Compile the C source code on the Terminal (Use -liio flag to dynamically link the LibIIO libraries)

        $ gcc adrv9002-iiostream.c -o adrv9002-iiostream -liio

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/adrv9002/adrv9002_local_c_terminal_compile.png" width="600" hspace="40"/><br>

- Run the C executable using sudo permissions. Password is **analog**.

        $ sudo ./adrv9002-iiostream

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/adrv9002/adrv9002_local_c_terminal_output_1.png" width="600" hspace="40"/><br>

### Shutting down the demo

* Power down the target. Launch a Root Terminal. Type the following  
  
        $ poweroff  

* Wait 30 seconds and then you can safely power down the DataStorm DAQ

***

__[Return to ADRV9002 Quick Start Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/ADRV9002-Platform-Quick-Start-Guide)__


[EVAL-ADRV9002NP/W1/PCBZ]: <https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/eval-adrv9002.html#eb-overview>
[TEI0022 Development Board]: <https://www.arrow.com/en/products/datastormdaq/trenz-electronic-gmbh>
[RG316 SMA RF Cables]: <https://www.arrow.com/en/products/135101-01-m0.25/amphenol-rf>