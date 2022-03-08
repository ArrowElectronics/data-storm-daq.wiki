
# Table of Contents

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_1.png" valign="middle" />  [DataStorm DAQ (Trenz Cyclone-V SoC Development Kit (TEI0022))](#datastorm-daq-trenz-cyclone-v-soc-development-kit-pn-tei0022)

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_2.png" valign="middle" />  [Analog Devices EVAL-AD4630-24FMCZ  Development Board](#analog-devices-ad463x--development-board)  
 
<br>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad463x/ad463x_platform_user_guide.png" width="800" hspace="40"/>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad463x/ad463x_board_arch_3.png" width="800"/>

The AD463x Platform uses 2 boards. The Cyclone-V SoC Development Kit, and the EVAL-AD4630-24FMCZ board connects via an FMC interface.


<br><br>

## [DataStorm DAQ (Trenz Cyclone-V SoC Development Kit (P/N: TEI0022))](https://shop.trenz-electronic.de/en/Products/Trenz-Electronic/) 

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/data_storm_daq_trenz.png" width="700" hspace="40"/>


The DataStorm DAQ is based on the Intel Cyclone V SoC FPGA. It features, 1GB DDR3 each for the HPS and FPGA, 32MB QSPI memory each for the HPS and FPGA, Ethernet, and Power.
For details, visit the Trenz Electronics [Technical Reference Manual](https://wiki.trenz-electronic.de/display/PD/TEI0022+TRM) Wiki page.

The major components of the DataStorm DAQ (Trenz Cyclone-V SoC Development Kit) are identified by numbers:


<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_1.png" valign="middle" />  [Intel Cyclone-V SoC](https://www.intel.com/content/www/us/en/products/details/fpga/cyclone/v.html)
  - SE Processor:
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
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_14.png" valign="middle" />  Intel MAX10   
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

## [Analog Devices AD463x  Development Board](https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/EVAL-AD4630-24.html#eb-overview)

The AD4630-24 is a two-channel, simultaneous sampling, Easy Drive, 2 MSPS successive approximation register (SAR) analog-to digital converter (ADC) that enables high performance data acquisition of multiple signals in a small form factor

The EVAL-AD4630-24FMCZ is an evaluation board that allows the user to evaluate the features of the ADC.

Full specifications on the AD4630-24 are available in the product data sheet, which should be consulted in conjunction with this user guide when working with the evaluation board.

Full descriptions of these products are available in their respective data sheets, which must be consulted when using the corresponding evaluation board. 

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad463x/ad463x_board_arch_4.png" width="1100" hspace="40"/>

<br><br>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_1.png" valign="middle" /> [AD4630-24]&reg; - Precision two channel 24-bit SAR ADC.<br>
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_2.png" valign="middle" /> [LTC6655] - Low noise amplifier driver.<br>
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_3.png" valign="middle" /> [ADA4945-1] - High Speed Fully Differential ADC Driver.<br>
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_4.png" valign="middle" /> [FXLH42245MPX] - Low Voltage, Dual Supply.<br> 
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_5.png" valign="middle" /> [FXL2T245L10X] - 2-bit,Signal translator with configurable voltage supply.<br> 
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_6.png" valign="middle" /> [LT1763CS8] - 500mA, Low Noise, LDO Micropower Regulators.<br> 
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_7.png" valign="middle" /> [LT8640SIV] - 42V, 6A Synchronous Step-Down Silent Switcher.<br>
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_8.png" valign="middle" /> [LT3093IDD] -Ultralow Noise, Ultrahigh PSRR Negative Linear Regulator.<br> 
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_9.png" valign="middle" /> [M24C02-DRDW8TP] -2-Kbit serial I²C bus EEPROM .<br> 


### Analog Devices AD463x Block Diagram
The block diagram of the EVAL-AD4630-24FMCZ® Eval board (below) shows the major components. Each analog input is differential input with each input having a ADA4896 amplifier with a gain of 1 as a buffer followed by ADA4895 amplifier for amplification. Conversion results from the AD4630-24 are communicated to the FPGA via the FMC-LPC connector using 8-channel SDO pin via SPI in serial interface mode along with BUSY_ECHO and CNV which are be used as control function in AD4630-24.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad463x/ad463x_board_arch_1.png" hspace="40" width="500" />

The AD4630-24 is a respectively 24bit, pin-compatible family of dual simultaneous sampling, high speed, low power, successive approximation register (SAR) analog-to-digital converters (ADCs). It incorporates the ADA4896 rail-to-rail output amplifier with Gain=1 to buffer the input signals before applying them to the ADC inputs. VCC and VIO is supplied though LT3042 and LTC1763 regulator respectively. and external reference voltage of +3.3V can be given through LTC6655. The AD4630-24 expects the input signals in range between GND and VCC, differential input full voltage swing equal to Vref. IO voltage supported by AD6430 is 1.8V however on board level shifter FXLH4224 converts 3.3V to 1.8V. The multiplexed signal BUSY_ECHO from AD4630-24 is demultiplexed using FXL2T245L as BUSY_FMC and SCK_OUT_FMC respectively.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad463x/ad463x_board_arch_2.png" hspace="20" width="900" />


***
  
[**Return to AD463x Board Architecture Table of Contents**](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD463x-Platform-Board-Architecture#table-of-contents)  \
[**Return to AD463x Platform Architecture Table of Contents**](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD463x-Platform-Architecture)  \
__[Return to Data Storm DAQ Platform Table of Contents](https://github.com/ArrowElectronics/data-storm-daq/wiki#table-of-contents)__

<br>  

<table><tr><td border="0"><i>Information on this site was obtained from</i></td><td>
<a href="https://wiki.analog.com/"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/></a></td></tr></table>

[AD4630-24]: <https://www.analog.com/en/products/AD4630-24.html#product-overview>
[LTC6655]: <https://www.analog.com/en/products/ltc6655.html>
[ADA4945-1]: <https://www.analog.com/en/products/ADA4945-1.html>
[FXLH42245MPX]: <https://www.onsemi.com/pdf/datasheet/fxlh42245-d.pdf>
[FXL2T245L10X]: <https://www.onsemi.com/pdf/datasheet/fxl2t245-d.pdf> 
[LT1763CS8]: <https://www.mouser.in/datasheet/2/609/1763fh-1271318.pdf>
[LT8640SIV]: <https://www.analog.com/media/en/technical-documentation/data-sheets/lt8640s-8643s.pdf>
[LT3093IDD]: <https://www.analog.com/media/en/technical-documentation/data-sheets/lt3093.pdf> 
[M24C02-DRDW8TP]: <https://www.digikey.com/en/products/detail/stmicroelectronics/M24C02-DRDW8TP-K/5175392>



