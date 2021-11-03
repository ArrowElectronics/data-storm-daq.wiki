In addition to the DataStorm DAQ development kit running either in standalone mode or remotely via Ethernet cable, it can also run for no-OS software while connected to computer via an usb cable.

## **Configuration for no-OS software access**

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/adrv9002/adrv9002_platform.png" width="900" />

The ADRV9002 Evaluation Platform in this configuration is comprised of the following components:

* Analog Devices [EVAL-ADRV9002NP/W1/PCBZ](https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/eval-adrv9002.html#eb-overview) data converter board
* Trenz Intel® Cyclone® V SoC [TEI0022 Development Board ](https://www.arrow.com/en/products/datastormdaq/trenz-electronic-gmbh) (includes 12VDC power supply)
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

## Run the demonstration standalone for no‐OS (CMOS Interface) (ADRV9002)
* [Build NO_OS](https://github.com/ArrowElectronics/data-storm-daq/wiki/ADRV9002-Platform-Build-no%E2%80%90OS)
* [Copy binary to sdcard](https://github.com/ArrowElectronics/data-storm-daq/wiki/ADRV9002-Platform-Build-Update-the-SD-Card-no%E2%80%90OS#copy-the-bootable-binary-file-to-the-sd-card)
* [Copy u-boot script to sdcard](https://github.com/ArrowElectronics/data-storm-daq/wiki/ADRV9002-Platform-Build-Update-the-SD-Card-no%E2%80%90OS#copy-the-custom-uboot-script-to-the-sd-card)
* [Copy JSON to sdcard](https://github.com/ArrowElectronics/data-storm-daq/wiki/ADRV9002-Platform-Build-Update-the-SD-Card-no%E2%80%90OS#copy-the-arguments-json-file-to-the-sd-card) and configure it for different data sources i:e DDS , INPUT DMA , TX_RX TESTPATTERN 

Power up the unit using this hardware configuration.

Application will be automatically run on the system boot up. No configuration is required.

Note: Error: Channel Must be in Standby State. If this error is encountered after power cycle, target board should be recovered from error.

Note: Please refer comments in JSON for data source selection i:e
  1. select device_mode i:e MIMO=0 & INDEPNEDENT=1 ToDo not supported
  2. select src_select i:e DDS Tone=0, DAC Buffer=2, Normal Mode=3, TX Test Pattern=10, RX Test Pattern=20
  3. Config adrv9001 internal loopback i:e intl_loopback = true
  4. select CMOS lane i:e CMOS_lane_sel =1 for one lane & CMOS_lane_sel = 4 for four lane

* Example:
Run INPUT DMA mode for 
   1. CMOS 1 LANE:
   Update argsConfig.json with following arguments
"Args": {
      "device_mode": 0,
      "src_select": 2,
      "intl_loopback": false,
      "CMOS_lane_sel": 1
   },
  2. CMOS 4 LANE:
  Update argsConfig.json with following arguments
"Args": {
      "device_mode": 0,
      "src_select": 2,
      "intl_loopback": false,
      "CMOS_lane_sel": 4
   },
* Refer OUTPUT logs [INPUT DMA logs](https://github.com/ArrowElectronics/data-storm-daq/blob/master/logs/dacbuf_ext_loopback_cmos_lane4.log) and its respective plot
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/adrv9002/adrv9001_noos_input_dma_cmos_4_lane.png" width="400" hspace="40"/>





Note: The snapshot demo images are based on ADRV9002, But similarly it can be applicable for other ADRV9001/2 platforms.




## Run the demonstration standalone for no‐OS (LVDS Interface) (TODO)

Power up the unit using this hardware configuration.

Application will be automatically run on the system boot up. No configuration is required.

Note: The snapshot demo images are based on ADRV9002, But similarly it can be applicable for other ADRV9001/2 platforms.



***


__[Return to ADRV9002 Quick Start Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/ADRV9002-Platform-Quick-Start-Guide)__

