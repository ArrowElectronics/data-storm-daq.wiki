In addition to the DataStorm DAQ development kit running either in standalone mode or remotely via Ethernet cable, it can also run for no-OS software while connected to computer via an usb cable.

## **Configuration for no-OS software access**

The DataStorm DAQ development kit is designed to run as a standalone desktop computer. Connect a keyboard, mouse and HDMI display to operate in this mode.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/adrv9002/adrv9002_platform_loopback.png" width="1000" hspace="40"/>

The ADRV9002 Evaluation Platform in this configuration is comprised of the following components:

* Analog Devices [EVAL-ADRV9002NP/W1/PCBZ](https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/eval-adrv9002.html#eb-overview) data converter board
* Trenz Intel® Cyclone® V SoC [TEI0022 Development Board ](https://www.arrow.com/en/products/datastormdaq/trenz-electronic-gmbh) (includes 12VDC power supply)
* Two (2) [RG316 SMA RF Cables](https://www.arrow.com/en/products/135101-01-m0.25/amphenol-rf)
* Monitor with HDMI input
* HDMI cable
* Keyboard and Mouse with USB connectors

## Assemble the Hardware

Follow the steps in the order shown below.

1. Insert the EVAL-ADRV9002NP/W1/PCBZ FMC connector into the FMC mating connector on the Trenz TEI0022 board
2. Attach the monitor to the TEI0022 using an HDMI cable
3. Attach the keyboard and mouse to the TEI0022 using any of the 4 USB ports
4. Connect the RG316 RF Cables between RX2A_IN and TX2_OUT SMA connectors
5. Connect the RG316 RF Cables between RX1A_IN and TX1_OUT SMA connectors

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/adrv9002/ADRV9002_loopback.png" width="300" hspace="40"/>

6. Connect the power supply to the TEI0022
7. Plug the AC-DC adapter into an AC outlet

## Configure BOOTSEL DIP Switches

Select the SD card as the boot source for the processor. **Modify the DIP switch settings to match the image below.**

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/bootsel_sw.png" width="600" hspace="40"/><br>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/datastorm_daq_bootsel.png" width="400" hspace="40"/><br>

### Configure FMC_VADJ DIP Switches

The FMC_VADJ power rails provide power to the EVAL-ADRV9002NP/W1/PCBZ via the FMC interface. This is an adjustable voltage. It must be set to 1.8V. **Failure to do so can potentially cause damage** to the EVAL-ADRV9002NP/W1/PCBZ. Modify the VID_SW DIP switch settings to select 1.8V.

**Modify the DIP switch settings to match the image below**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/vid_sw.png" width="700" hspace="40"/>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/datastorm_daq_vid_1p8.png" width="400" hspace="40"/>


## Run the demonstration standalone for no‐OS (CMOS Interface) (ADRV9002)

Power up the unit using this hardware configuration.

Application will be automatically run on the system boot up. No configuration is required.

Note: The snapshot demo images are based on ADRV9002, But similarly it can be applicable for other ADRV9001/2 platforms.




## Run the demonstration standalone for no‐OS (LVDS Interface) (ADRV9002)

Power up the unit using this hardware configuration.

Application will be automatically run on the system boot up. No configuration is required.

Note: The snapshot demo images are based on ADRV9002, But similarly it can be applicable for other ADRV9001/2 platforms.



***


__[Return to ADRV9002 Quick Start Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/ADRV9002-Platform-Quick-Start-Guide)__

