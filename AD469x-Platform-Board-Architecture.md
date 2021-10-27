
# Table of Contents

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_1.png" valign="middle" />  [DataStorm DAQ (Trenz Cyclone-V SoC Development Kit (TEI0022))](#datastorm-daq-trenz-cyclone-v-soc-development-kit-pn-tei0022)

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_2.png" valign="middle" />  [Analog Devices EVAL-AD469x-FMCZ  Development Board](#analog-devices-ad469x--development-board )  
 
<br>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad469x/ad469x_platform_n.png" width="800" hspace="40"/>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad469x/ad469x_platform_bd_n.png" width="800"/>

The AD469x Platform uses 2 boards. The Cyclone-V SoC Development Kit, and the EVAL-AD469x-FMCZ board connects via an FMC interface.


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

## [Analog Devices AD469x  Development Board](https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/eval-ad4696.html)

The AD4695/AD4696 are low power, 16-channel, 16-bit, 500 kSPS/1 MSPS, multiplexed, precision SAR analog-to-digital converter (ADC) that enables
high performance data acquisition of multiple signals in a small form factor

The EVAL-AD469x-FMCZ is an evaluation board that allows the user to evaluate the features of the ADC.

Full specifications on the AD469x are available in the product data sheet, which should be consulted in conjunction with this user guide when working with the evaluation board.

Full descriptions of these products are available in their respective data sheets, which must be consulted when using the corresponding evaluation board. 

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad469x/eval-ad469x-fmcz_n.png" width="1100" hspace="40"/>

<br><br>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_1.png" valign="middle" /> [AD469x]&reg; - Precision sixteen channel 16-bit SAR ADC.<br>
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_2.png" valign="middle" /> [LT6237] - Low noise amplifier driver.<br>
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_3.png" valign="middle" /> [ADA4841] - Low Noise buffer amplifier.<br>
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_4.png" valign="middle" /> [ADR4550] - Low Noise Low power 5V volatge reference.<br>
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_5.png" valign="middle" /> [ADM660] - Charge pump volatge inverter
for -3.3V. <br>
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_6.png" valign="middle" /> [LT3032] - Low noise voltage regulator for +3.3v and -2.5V.<br>
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_7.png" valign="middle" /> [LT1761] - Low noise, low dropout regulators for +1.8V.<br>
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_8.png" valign="middle" /> [ADP7142] - CMOS, low dropout (LDO) linear regulator for +7.5V.<br>
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_9.png" valign="middle" /> EEPROM   


### Analog Devices AD469x Block Diagram
The AD4695/AD4696 are low power, 16-channel, 16-bit, 500 kSPS/1 MSPS, multiplexed, precision SAR ADCs. The AD4695/AD4696 offer valid first conversion results even after being idle for long periods of time.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad469x/eval-ad469x_bd.png" hspace="40" width="500" />

The evaluation board includes an on-board 5 V reference, an ADC driver amplifier for all 16 AD469x channels, the ability to configure driver amplifiers on Channel IN0 and Channel IN1 in many common configurations, and configurable dc voltage levels for the IN2 through the IN15 channels.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad469x/ad469x_in.PNG" hspace="20" width="400" />


***
  
[**Return to AD469x Board Architecture Table of Contents**](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD469x-Platform-Board-Architecture#table-of-contents)  \
[**Return to AD469x Platform Architecture Table of Contents**](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD469x-Platform-Architecture)  \
__[Return to Data Storm DAQ Platform Table of Contents](https://github.com/ArrowElectronics/data-storm-daq/wiki#table-of-contents)__

<br>  

<table><tr><td border="0"><i>Information on this site was obtained from</i></td><td>
<a href="https://wiki.analog.com/"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/></a></td></tr></table>

[AD469x]: <https://www.analog.com/en/products/ad4696.html>
[LT6237]: <https://www.analog.com/en/products/lt6237.html>
[ADA4841]: <https://www.analog.com/en/products/ada4841-1.html>
[ADR4550]: <https://www.analog.com/en/products/adr4550.html>
[ADM660]: <https://www.analog.com/en/products/adm660.html>
[LT3032]: <https://www.analog.com/en/products/lt3032.html>
[LT1761]: <https://www.analog.com/en/products/lt1761.html>
[ADP7142]: <https://www.analog.com/en/products/adp7142.html>