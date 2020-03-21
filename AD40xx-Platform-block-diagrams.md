## Board Block Diagrams


### Trenz TEI0022 Block Diagram

The Trenz TEI0022 board contains 2 FPGA devices and many peripheral devices. The Primary FPGA is the Cyclone V SoC and the MAX10 FPGA has a support role in monitoring power rails, reading push buttons, driving LED's, and optionally configuring the Cyclone V SoC.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/trenz_tei0022_bd.png" width="800" />

The major components of the Trenz Cyclone-V SoC Development Kit are identified by numbers:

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
### Analog Devices AD400x Block Diagram

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/EVAL-AD400XFMCZ_bd.png" hspace="40" width="500" />

The [EVAL-AD400xFMCZ](https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/eval-ad400x-fmcz.html) is a family of boards.

The EVAL-AD4000FMCZ/EVAL-AD4001FMCZ/EVAL-AD4002FMCZ/EVAL-AD4003FMCZ/EVAL-AD4020FMCZ evaluation boards support the [AD4000BRMZ], [AD4001BRMZ], [AD4002BRMZ], [AD4003BRMZ], and [AD4020BRMZ] devices respectively. However, these boards can be used to evaluate the performance of the AD4004, AD4005, AD4006, AD4007, AD4008, AD4010, AD4011, AD4021, and AD4022 by limiting the sample rate in the evaluation software to the maximum sample rate of the specific ADC. For example, the AD4000 on the EVAL-AD4000FMCZ can be used to evaluate the performance of the AD4004 if the sample rate is limited to 1 MSPS. See the data sheet of each product for the corresponding evaluation board.

On-board components include a high precision buffered band gap 5.0 V reference ([ADR4550]), a reference buffer ([ADA4807-1]), a common-mode buffer ([ADA4807-1]), a signal conditioning circuit with two op amps ([ADA4807-1]), and a power supply to derive the necessary voltage levels to supply all voltage needs.

<br><br>
#### [Return to Board Block Diagrams Page](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD40xx-Platform-block-diagrams#board-block-diagrams)
#### [Return to Developer Resources Page](https://github.com/ArrowElectronics/data-storm-daq/wiki#developer-resources)

[AD4000BRMZ]: <https://www.analog.com/en/products/ad4000.html?doc=UG-1042.pdf> 
[AD4001BRMZ]: <https://www.analog.com/en/products/ad4001.html?doc=UG-1042.pdf> 
[AD4002BRMZ]: <https://www.analog.com/en/products/ad4002.html?doc=UG-1042.pdf>
[AD4003BRMZ]: <https://www.analog.com/en/products/ad4003.html?doc=UG-1042.pdf>
[AD4020BRMZ]: <https://www.analog.com/en/products/ad4020.html?doc=UG-1042.pdf> 
[ADR4550]: <https://www.analog.com/en/products/adr4550.html>
[ADA4807-1]: <https://www.analog.com/en/products/ada4807-1.html>