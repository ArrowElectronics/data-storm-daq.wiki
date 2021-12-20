In addition to the DataStorm DAQ development kit running either in standalone hardware configuration or remote configuration via an Ethernet cable, it can also run no-OS baremetal software while being connected to a PC via a USB cable.

## **Configuration for no-OS software access**

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/adrv9002/adrv9002_platform.png" width="900" />

The ADRV9002 Evaluation Platform in this configuration is comprised of the following components:

* Analog Devices [EVAL-ADRV9002NP/W1/PCBZ](https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/eval-adrv9002.html#eb-overview) data converter board
* DataStorm DAQ (Trenz Intel&reg; Cyclone&reg; V SoC [TEI0022 Development Board](https://www.arrow.com/en/products/datastormdaq/trenz-electronic-gmbh)) (includes 12VDC power supply)
* Two (2) [RG316 SMA RF Cables](https://www.arrow.com/en/products/135101-01-m0.25/amphenol-rf)

## Assemble the Hardware

Follow the steps in the order shown below.

1. Insert the EVAL-ADRV9002NP/W1/PCBZ FMC connector into the FMC mating connector on the Trenz TEI0022 board
2. Connect the RG316 RF Cables between RX2A_IN and TX2_OUT SMA connectors
3. Connect the RG316 RF Cables between RX1A_IN and TX1_OUT SMA connectors

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/adrv9002/ADRV9002_loopback.png" width="300" hspace="40"/>

4. Connect the power supply to the TEI0022
5. Plug the AC-DC adapter into an AC outlet

## Configure BOOTSEL DIP Switches

Select the SD card as the boot source for the processor. **Modify the DIP switch settings to match the image below.**

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/bootsel_sw.png" width="600" hspace="40"/><br>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/datastorm_daq_bootsel.png" width="400" hspace="40"/><br>

### Configure FMC_VADJ DIP Switches

The FMC_VADJ power rails provide power to the EVAL-ADRV9002NP/W1/PCBZ via the FMC interface. This is an adjustable voltage. It must be set to 1.8V. **Failure to do so can potentially cause damage** to the EVAL-ADRV9002NP/W1/PCBZ. Modify the VID_SW DIP switch settings to select 1.8V.

**Modify the DIP switch settings to match the image below**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/vid_sw.png" width="700" hspace="40"/>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/datastorm_daq_vid_1p8.png" width="400" hspace="40"/>


### Software for no-OS access 

There are a few software components that need to be installed in order to run this demo successfully:

1. A SW terminal like [Tera Term VT](https://osdn.net/projects/ttssh2/releases/)  or [Putty](https://www.putty.org/) 

### Connect to the target terminal

* A wired Micro USB serial port connection between the host PC and the embedded target is required
* Launch a terminal program like [Tera Term VT](https://osdn.net/projects/ttssh2/releases/) or [Putty](https://www.putty.org/) and connect via __serial port__ to interact with the demo
* Select __115200__ baud
* __[Select the appropriate target COM port](https://superuser.com/questions/1059447/how-to-check-com-ports-in-windows-10)__

## Run the demonstration standalone for no‐OS (CMOS Interface) (ADRV9002)
**NOTE**: If _"Channel Must be in Standby State"_ error is encountered after power cycle, target board should be recovered from error.

The JSON file argsConfig.json can be used to configure the ADRV9002 device on every power-up of the no-OS image. Currently initial values have been set which will let the device run in an out-of-the-box configuration of CMOS 1-Lane with an external loopback connected. The user can modify the argsConfig.json file as per their requirement of the application.

**NOTE**: Please refer comments in the JSON file for all the available device configuration options. The ADRV9002 device in the CMOS Interface can be run on 1-Lane and 4-Lane modes.

To run in CMOS 1-Lane mode, the _Args_ the JSON file argsConfig.json can be modified as follows.

     "Args": {
         "device_mode": 0,
         "src_select": 2,
         "intl_loopback": false,
         "CMOS_lane_sel": 1
      },

To run in CMOS 4-Lane mode, the _Args_ in JSON file argsConfig.json can be modified as follows.

      "Args": {
         "device_mode": 0,
         "src_select": 2,
         "intl_loopback": false,
         "CMOS_lane_sel": 4
      },

* Refer OUTPUT logs [INPUT DMA logs](https://github.com/ArrowElectronics/data-storm-daq/blob/master/logs/dacbuf_ext_loopback_cmos_lane4.log) and its respective plot
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/adrv9002/adrv9001_noos_input_dma_cmos_4_lane.png" width="400" hspace="40"/>

Note: The snapshot demo images are based on ADRV9002, But similarly it can be applicable for other ADRV9001/2 platforms.

## Run the demonstration standalone for no‐OS (LVDS Interface) (To-Do)

Power up the unit using this hardware configuration.

Application will be automatically run on the system boot up. No configuration is required.

Note: The snapshot demo images are based on ADRV9002, But similarly it can be applicable for other ADRV9001/2 platforms.



***


__[Return to ADRV9002 Quick Start Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/ADRV9002-Platform-Quick-Start-Guide)__

