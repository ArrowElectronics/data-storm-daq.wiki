
# Table of Contents

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_1.png" valign="middle" />  [DataStorm DAQ (Trenz Cyclone-V SoC Development Kit (TEI0022))](#datastorm-daq-trenz-cyclone-v-soc-development-kit-pn-tei0022)

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_2.png" valign="middle" />  [Analog Devices EVAL-AD7768FMCZ  Development Board](#analog-devices-ad7768-development-board)  
 
<br>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad7768/ad7768_platform_n.png" width="900" hspace="40"/>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad7768/ad7768_platform_bd_n.png" width="800"/>

The AD7768 Platform uses 2 boards. The Cyclone-V SoC Development Kit, and the EVAL-AD7768FMCZ board connects via an FMC interface.


<br><br>



## [DataStorm DAQ (Trenz Cyclone-V SoC Development Kit (P/N: TEI0022))](https://shop.trenz-electronic.de/en/Products/Trenz-Electronic/) 

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/data_storm_daq_trenz.png" width="700" hspace="40"/>


The DataStorm DAQ is based on the Intel Cyclone V SoC FPGA. It features, 1GB DDR3 each for the HPS and FPGA, 32MB QSPI memory each for the HPS and FPGA, Ethernet, and Power.
For details, visit the Trenz Electronics [Technical Reference Manual](https://wiki.trenz-electronic.de/display/PD/TEI0022+TRM) Wiki page.

The major components of the DataStorm DAQ are identified by numbers:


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

## [Analog Devices AD7768 Development Board](https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/EVAL-AD7768FMCZ.html)

The EVAL-AD7768FMCZ evaluation kit features the AD7768 24-bit, 256 kSPS, analog-to-digital converter (ADC). A 7V to 9V external bench top supply is regulated to 5V and 3.3V to supply the AD7768 and support components. 

The EVAL-AD7768FMCZ is an evaluation board that allows the user to evaluate the features of the ADC.

Full specifications on the AD7768 are available in the product data sheet, which should be consulted in conjunction with this user guide when working with the evaluation board.

Full descriptions of these products are available in their respective data sheets, which must be consulted when using the corresponding evaluation board. 

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad7768/eval-ad7768fmcz_n.png" width="1100" hspace="40"/>

<br><br>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_1.png" valign="middle" /> [AD7768]&reg; - Precision simultaneous 8-ch 24-bit Sigma-Delta ADC   
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_2.png" valign="middle" />  [ADA4896-2] - Low Power Rail-to-Rail Output Amplifier for A7 input   
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_3.png" valign="middle" />  [ADA4896-2] - Low Power Rail-to-Rail Output Amplifier for A6 input   
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_4.png" valign="middle" />  [ADA4896-2] - Low Power Rail-to-Rail Output Amplifier for A5 input   
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_5.png" valign="middle" />  [ADA4896-2] - Low Power Rail-to-Rail Output Amplifier for A4 input   
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_6.png" valign="middle" />  [ADA4896-2] - Low Power Rail-to-Rail Output Amplifier for A0 input   
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_7.png" valign="middle" />  [ADA4896-2] - Low Power Rail-to-Rail Output Amplifier for A1 input   
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_8.png" valign="middle" />  [ADA4896-2] - Low Power Rail-to-Rail Output Amplifier for A2 input   
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_9.png" valign="middle" />  [ADA4896-2] - Low Power Rail-to-Rail Output Amplifier for A3 input   
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_10.png" valign="middle" />  Power Supply Circuit   
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_11.png" valign="middle" />  Precision Voltage Reference Circuit   
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_12.png" valign="middle" />  EEPROM   

### Analog Devices AD7768 Block Diagram

The block diagram of the EVAL-AD7768FMCZ&reg; Eval board (below) shows the major components.  Each analog input has the option of using the ADA4896-2 amplifier with a gain of 1 or bypassing it using jumpers. conversion results from the AD7768 are communicated to the FPGA via the FMC-LPC connector using 8 source synchronous serial streams. There is also an SPI interface for Control functions.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad7768/eval-ad7768_bd.png" hspace="40" width="500" />

The EVAL-AD7768FMCZ evaluation kit features the AD7768 24-bit, 256 kSPS, analog-to-digital converter (ADC). It incorporates the [ADA4896-2] rail-to-rail output amplifier with Gain=1 to buffer the input signals before applying them to the ADC inputs. 
The AD7768 expects the input signals to swing between AVSS and AVDD1. However, the EVAL-AD7768FMCZ board is set up to use the ADA4896 buffers which offset the inputs by __VCOM__. __VCOM__ starts out as an output from the AD7768 __(VCM_OUT)__ at (AVDD1-AVSS)/2 and goes through select jumpers (0 ohm resistors) SL19 and SL15, and unity gain voltage follower as seen below. This means that the user is expected to provide a true differential input centered at AVSS, and the VCOM takes care of shifting it up.

By default, SL19 and SL15 are set to position A.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad7768/ad7768_vcom.png" hspace="40" width="800" />

***
  
[**Return to AD7768 Board Architecture Table of Contents**](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7768-Platform-Board-Architecture#table-of-contents)  \
[**Return to AD7768 Platform Architecture Table of Contents**](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7768-Platform-Architecture)  \
__[Return to Data Storm DAQ Platform Table of Contents](https://github.com/ArrowElectronics/data-storm-daq/wiki#table-of-contents)__

<br>  

<table><tr><td border="0"><i>Information on this site was obtained from</i></td><td>
<a href="https://wiki.analog.com/"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/></a></td></tr></table>

[AD7768]: <https://www.analog.com/en/products/ad7768.html>
[ADA4896-2]: <https://www.analog.com/en/products/ada4896-2.html#>

