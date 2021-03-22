
# Table of Contents


<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_1.png" valign="middle" />  [Trenz Cyclone-V SoC Development Kit (TEI0022)](#trenz-cyclone-vs-development-kit)

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_2.png" valign="middle" />  [Analog Devices EVAL-ADRV9002NP/W1/PCBZ Development Board](#analog-devices-adrv9002-development-board)  
  
<br><br>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/adrv9002/adrv9002_platform_n.png" width="900" hspace="40"/>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/adrv9002/adrv9002_platform_bd_n.png" width="831" hspace="40"/>

The ADRV9002 Platform uses 2 boards. These are the Cyclone-V SoC Development Kit, and the EVAL-ADRV9002NP/W1/PCBZ (or EVAL-ADRV9002NP/W2/PCBZ) board which connect together via an FMC interface.


<br><br>


<br><br>


## Trenz Cyclone-V SoC Development Kit

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/data_storm_daq_trenz.png" width="700" hspace="40"/>


The [Trenz Electronics TEI0022 SoC Development Kit](https://shop.trenz-electronic.de/en/Products/Trenz-Electronic/) is based on the Intel Cyclone V SoC FPGA. It features, 1GB DDR3 each for the HPS and FPGA, 32MB QSPI memory each for the HPS and FPGA, Ethernet, and Power.
For details, visit the Trenz Electronics [Technical Reference Manual](https://wiki.trenz-electronic.de/display/PD/TEI0022+TRM) Wiki page.

The major components of the Trenz Cyclone-V SoC Development Kit are identified by numbers:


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
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_14.png" valign="middle" />  Intel MAX-10   
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_15.png" valign="middle" />  micro-USB to UART Connector for HPS Console   
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_16.png" valign="middle" />  USB to JTAG and UART FTDI Bridge   
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_17.png" valign="middle" />  micro-USB to JTAG and UART Connector for FPGA   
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

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/trenz_c5soc_bd.png" width="900" hspace="40"/>

<br><br>

## Analog Devices ADRV9002 Development Board

The [EVAL-ADRV9002 development board](https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/eval-adrv9002.html) comes in 2 flavors, one is Low Band (EVAL-ADRV9002NP/W1/PCBZ) which supports a RF frequency range of 30MHz to 3GHz, and one High Band (EVAL-ADRV9002NP/W2/PCBZ) which supports a RF frequency range of 3GHz to 6GHz.
Two power rails enter the board from the FMC connector, 12VDC and 3.3_AUX. The [ADP5056] is used to generate 3 other rails; 1.8V, 1.3V, and 1.0V. Each of these rails has an analog and a digital version where each can have their voltages and current consumption monitored by an [ADM1293] via I2C bus.

The reference clock can come from an on-board 38.4MHz TCXO, or via J501 SMA connector. These 2 clock sources go thought an RF switch ([HMC849A]). The switch select is controlled by a mechanical slide switch (S501). The selected clock is then distributed to the ADRV9002 and FPGA usingthe [ADCLK944] clock fanout buffer.

A MultiChip Synchronization (MCS) signal source can be brought in via SMA J502 and distributed, by another ADCLK944, to the ADRV9002 and the FPGA..


Full descriptions of these products are available in their respective data sheets, which must be consulted when using the corresponding evaluation board. 

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/adrv9002/EVAL-ADRV9002_top_bottom_n.png" width="1100"/>   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_1.png" valign="middle" /> [ADRV9002] - RF Transceiver   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_2.png" valign="middle" /> [ADP1762] -  Low Noise CMOS LDO   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_3.png" valign="middle" /> [ADM1293] - Digital Power Monitor with PMbus   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_4.png" valign="middle" /> EEPROM   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_5.png" valign="middle" /> 38.4MHz TCXO   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_6.png" valign="middle" />   [ADP5056] - Triple Buck Regulator Integrated Power Solution   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_7.png" valign="middle" />   [LTC3621] - 17V Buck Regulator   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_8.png" valign="middle" />   [ADCLK944] 4 Output LVPECL Clock Fanout Buffer   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_9.png" valign="middle" />   [HMC849A] - High Isolation SPDT Switch, DC to 6GHz   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_10.png" valign="middle" />   [AD8045] - Ultralow Distortion, high speed OpAmp   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_11.png" valign="middle" />   [ADP1755] - 1.2A LDO   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_12.png" valign="middle" />   LPC FMC Connector   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_13.png" valign="middle" />   SMA - MCS Input   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_14.png" valign="middle" />   SMA - DEV_CLK Input   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_15.png" valign="middle" />   Clock Source Select slide switch   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_16.png" valign="middle" />   SMA - TX2 Output   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_17.png" valign="middle" />   SMA - Rx2A Input   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_18.png" valign="middle" />   SMA - LO2 Input   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_19.png" valign="middle" />   SMA - Rx2B Input   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_20.png" valign="middle" />   SMA - Rx1B Input   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_21.png" valign="middle" />   SMA - LO1 Input   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_22.png" valign="middle" />   SMA - Rx1A Input   \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_23.png" valign="middle" />   SMA - Tx1 Output   


### Analog Devices ADRV9002 Block Diagram

The block diagram of the EVAL-ADRV9002NP/Wx/PCBZ board (below) shows the major components.  
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/adrv9002/adrv9002_bd.png" width="500" hspace="40"/>


<br><br>  
  
  
***

__[Return to ADRV9002 Board Architecture Table of Contents](https://github.com/ArrowElectronics/data-storm-daq/wiki/ADRV9002-Platform-Board-Architecture#table-of-contents)__   
__[Return to ADRV9002 Platform Architecture Table of Contents](https://github.com/ArrowElectronics/data-storm-daq/wiki/ADRV9002-Platform-Architecture)__   
__[Return to Data Storm DAQ Platform Table of Contents](https://github.com/ArrowElectronics/data-storm-daq/wiki#table-of-contents)__

[ADRV9002]: <https://www.analog.com/en/products/adrv9002.html>
[ADP5056]: <https://www.analog.com/en/products/adp5056.html>
[ADM1293]: <https://www.analog.com/en/products/adm1293.html>
[ADP1755]: <https://www.analog.com/en/products/adp1755.html>
[ADP1762]: <https://www.analog.com/en/products/adp1762.html>
[LTC3621]: <https://www.analog.com/en/products/ltc3621.html>
[HMC849A]: <https://www.analog.com/media/en/technical-documentation/data-sheets/hmc849a.pdf>
[ADCLK944]: <https://www.analog.com/en/products/adclk944.html>
[AD8045]: <https://www.analog.com/en/products/ad8045.html>
[Intel Cyclone-V SoC]: <https://www.intel.com/content/www/us/en/products/programmable/soc/cyclone-v.html>



