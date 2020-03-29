# Trenz TEI0022 Carrier Card Block Diagram

The Trenz TEI0022 board contains 2 FPGA devices and many peripheral devices. The Primary FPGA is the Cyclone V SoC and the MAX10 FPGA has a support role in monitoring power rails, reading push buttons, driving LED's, and optionally configuring the Cyclone V SoC.

<p>
<span id="drawio-macro-content-654b52b3-f587-47bc-b12a-f789f5f29baf" style="position: relative; display: inline-block; max-width: 100%; overflow: hidden; border: 1px solid transparent; width: 584px;"> <img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/trenz_tei0022_bd.png" border="0" style="width: 100%; box-sizing: border-box; padding: 8px; border: 1px solid rgb(208, 208, 208); cursor: pointer;">
</span>
</p>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/Trenz-TEI0022_n.png" width="900" hspace="40"/>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_1.png" valign="middle" />  [Intel Cyclone-V SoC]
  - SX Processor:
    -	Single or Dual ARM Cortex&reg; A9 MPU
    -	Up to 925 MHz max clock speed
    -	32KB L1 Program Cache (per core)
    -	32KB L1 Data Cache (per core)
    -	512 KB L2 Cache (shared)
    -	181 HPS I/O pins
    -   1 Hard Memory Controller (LPDDR2, DDR2, DDR3)
  - FPGA Fabric:
    - Up to 110K Logic Elements (LE)
    - Up to 5.5Mb M10K Memory
    - Up to 621Kb MLAB Memory
    - Up To 112 Variable Precision DSP blocks 
    - Up to 224 18x18 multipliers 
    - Up to 288 User FPGA I/O pins
    - 1 Hard Memory Controller (LPDDR2, DDR2, DDR3)

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_2.png" valign="middle" />  FPGA DDR3

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_3.png" valign="middle" />  HPS DDR3

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_4.png" valign="middle" />  FMC LPC Connector

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_5.png" valign="middle" />  PMOD x4

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_6.png" valign="middle" />  microSD Card Connector

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_7.png" valign="middle" />  Ethernet PHY

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_8.png" valign="middle" />  RJ-45 Ethernet Connector

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_9.png" valign="middle" />  USB PHY

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_10.png" valign="middle" />  USB HUB

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_11.png" valign="middle" />  dual USB-A Connector

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_12.png" valign="middle" />  HDMI Transmitter

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_13.png" valign="middle" />  HDMI Connector

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_14.png" valign="middle" />  Intel MAX10-

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_15.png" valign="middle" />  micro-USB to UART Interface

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_16.png" valign="middle" />  USB to JTAG and UART

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_17.png" valign="middle" />  micro-USB to JTAG and UART Connector

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_18.png" valign="middle" />  SMA Connector

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_19.png" valign="middle" />  Push Button

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_20.png" valign="middle" />  LED

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_21.png" valign="middle" />  4-bit DIP Switch

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_22.png" valign="middle" />  12 VDC Power Jack

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_23.png" valign="middle" />  Clock Generator

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_24.png" valign="middle" />  Programmable Clock Generator

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_25.png" valign="middle" />  QSPI for HPS

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_26.png" valign="middle" />  QSPI for FPGA

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_27.png" valign="middle" />  Temperature Sensor

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_28.png" valign="middle" />  EEPROM


<br><br>
#### [Return to Developer Resources Page](https://github.com/ArrowElectronics/data-storm-daq/wiki/Developr-Resources)

[Intel Cyclone-V SoC]: <https://www.intel.com/content/www/us/en/products/programmable/soc/cyclone-v.html>
