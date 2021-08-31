
## Table of Contents


<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_1.png" valign="middle" />  [DataStorm DAQ (Trenz Cyclone-V SoC Development Kit (TEI0022))](#datastorm-daq-trenz-cyclone-v-soc-development-kit-pn-tei0022) 

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_2.png" valign="middle" />  [Analog Devices EVAL-AD400x-FMCZ Development Board](#analog-devices-ad400x-development-board)    
 


<br><br>  

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/data_storm_daq_dk_n.png" width="900" hspace="40"/>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/data-storm-daq-dk-bd_n.png" width="800"/>

The AD40xx Platform uses 2 boards. The Cyclone-V SoC Development Kit, and the EVAL-AD400x-FMCZ board connects via an FMC interface.
  


<br><br>

## DataStorm DAQ (Trenz Cyclone V SoC Development Kit (P/N: TEI0022))   
 

 

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/data_storm_daq_trenz.png" width="700" hspace="40"/>


The [DataStorm DAQ](https://shop.trenz-electronic.de/en/Products/Trenz-Electronic/) is based on the Intel Cyclone V SoC FPGA. It features, 1GB DDR3 each for the HPS and FPGA, 32MB QSPI memory each for the HPS and FPGA, Ethernet, and Power.
For details, visit the Trenz Electronics [Technical Reference Manual](https://wiki.trenz-electronic.de/display/PD/TEI0022+TRM) Wiki page.

The major components of the DataStorm DAQ are identified by numbers:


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

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_2.png" valign="middle" />  FPGA DDR3  \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_3.png" valign="middle" />  HPS DDR3  \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_4.png" valign="middle" />  FMC LPC Connector  \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_5.png" valign="middle" />  PMOD x4  \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_6.png" valign="middle" />  microSD Card Connector  \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_7.png" valign="middle" />  Ethernet PHY  \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_8.png" valign="middle" />  RJ-45 Ethernet Connector  \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_9.png" valign="middle" />  USB PHY  \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_10.png" valign="middle" />  USB HUB  \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_11.png" valign="middle" />  dual USB-A Connector  \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_12.png" valign="middle" />  HDMI Transmitter  \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_13.png" valign="middle" />  HDMI Connector  \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_14.png" valign="middle" />  Intel MAX10  \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_15.png" valign="middle" />  micro-USB to UART Connector for HPS Console  \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_16.png" valign="middle" />  USB to JTAG and UART FTDI Bridge  \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_17.png" valign="middle" />  micro-USB to JTAG and UART Connector for FPGA  \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_18.png" valign="middle" />  SMA Connector  \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_19.png" valign="middle" />  Push Button  \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_20.png" valign="middle" />  LED  \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_21.png" valign="middle" />  4-bit DIP Switch  \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_22.png" valign="middle" />  12 VDC Power Jack  \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_23.png" valign="middle" />  Clock Generator  \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_24.png" valign="middle" />  Programmable Clock Generator  \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_25.png" valign="middle" />  QSPI for HPS  \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_26.png" valign="middle" />  QSPI for FPGA  \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_27.png" valign="middle" />  Temperature Sensor  \
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_28.png" valign="middle" />  EEPROM     


<br><br>  


<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/trenz_c5soc_bd.png" width="900" hspace="40"/>  

<br><br>  
<br><br>  
  
## Analog Devices AD400x Development Board  


The [AD4000/AD4001/AD4002/AD4003/AD4020 family of evaluation boards](https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/EVAL-AD400x-FMCZ.html) enables quick, simplified evaluation of the AD4000 family of 16-/18-/20-bit, precision successive approximation register (SAR) analog-to-digital converters (ADCs). The AD4000/AD4001/AD4002/AD4003/AD4020 are low power, 16-bit/18-bit/20-bit, precision SAR ADCs that offer high performance with throughputs up to 2 MSPS (1.8 MSPS for the AD4020). The evaluation board demonstrates the performance of the AD4000/AD4001/AD4002/AD4003/AD4020 family of ADCs and provides a simplified interface for a variety of system applications.

The EVAL-AD4000FMCZ/EVAL-AD4001FMCZ/EVAL-AD4002FMCZ/EVAL-AD4003FMCZ/EVAL-AD4020FMCZ evaluation boards, accessible from the [EVAL-AD400x-FMCZ](https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/EVAL-AD400x-FMCZ.html) product page, are ideal for use with a field-programmable gate array (FPGA) mezzanine card (FMC) low pin count (LPC) connector.

On-board components include a high precision buffered band gap 5.0 V reference ([ADR4550]), a reference buffer ([ADA4807-1]), a common-mode buffer ([ADA4807-1]), a signal conditioning circuit with two op amps ([ADA4807-1]), and a power supply to derive the necessary voltage levels to supply all voltage needs.

The EVAL-AD4000FMCZ, EVAL-AD4001FMCZ, EVAL-AD4002FMCZ, EVAL-AD4003FMCZ, and EVAL-AD4020FMCZ are populated with the AD4000, AD4001, AD4002, AD4003, and AD4020, respectively. However, these boards can be used to evaluate the performance of the AD4004, AD4005, AD4006, AD4007, AD4008, AD4010, AD4011, AD4021, and AD4022 by limiting the sample rate in the evaluation software to the maximum sample rate of the specific ADC. For example, the AD4000 on the EVAL-AD4000FMCZ can be used to evaluate the performance of the AD4004 if the sample rate is limited to 1 MSPS. See the data sheet of each product for the corresponding evaluation board.


Full descriptions of these products are available in their respective data sheets, which must be consulted when using the corresponding evaluation board. 

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/EVAL-AD400XFMCZ_n.png" width="1100" hspace="40"/>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_1.png" valign="middle" /> [AD4020]&reg; - Easy Drive, Differential SAR ADC

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_2.png" valign="middle" /> [ADR4550]&reg; -  High precision buffered band gap 5.0 V reference


<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_3.png" valign="middle" /> [ADA4807-1]&reg; - Reference buffer

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_4.png" valign="middle" /> [ADA4807-1]&reg; - Common-mode buffer

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_5.png" valign="middle" /> [ADA4807-1]&reg; - Signal conditioning circuit with two op amps

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_6.png" valign="middle" />   Power Supply circuits


The develpment board comes with:
* Two 8GB SD cards:
    - One for Linux driver and IIO Scope (AD-FMC-SDCARD)
    - One for Windows-based GUI (AD400x&reg;-SDCARD)

### Analog Devices AD400x Block Diagram

The block diagram of the EVAL-AD400x-FMCZ&reg; Eval board (below) shows the major components.  

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/EVAL-AD400XFMCZ_bd.png" hspace="40" width="500" />

The [EVAL-AD400xFMCZ](https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/eval-ad400x-fmcz.html) is a family of boards.

The EVAL-AD4000FMCZ/EVAL-AD4001FMCZ/EVAL-AD4002FMCZ/EVAL-AD4003FMCZ/EVAL-AD4020FMCZ evaluation boards support the [AD4000BRMZ], [AD4001BRMZ], [AD4002BRMZ], [AD4003BRMZ], and [AD4020BRMZ] devices respectively. However, these boards can be used to evaluate the performance of the AD4004, AD4005, AD4006, AD4007, AD4008, AD4010, AD4011, AD4021, and AD4022 by limiting the sample rate in the evaluation software to the maximum sample rate of the specific ADC. For example, the AD4000 on the EVAL-AD4000FMCZ can be used to evaluate the performance of the AD4004 if the sample rate is limited to 1 MSPS. See the data sheet of each product for the corresponding evaluation board.

On-board components include a high precision buffered band gap 5.0 V reference ([ADR4550]), a reference buffer ([ADA4807-1]), a common-mode buffer ([ADA4807-1]), a signal conditioning circuit with two op amps ([ADA4807-1]), and a power supply to derive the necessary voltage levels to supply all voltage needs.

The AD4020 expects the input signals to swing between GND and VREF. However, the EVAL-AD4020FMCZ board is set up to use the ADA4807 buffers which has its input offset by __VCM__. __VCM__ is set to +2.5V. This means that the user is expected to provide a true differential input centered at GND, and the VCOM takes care of shifting it up.


***
<br> 

[**Return to AD40XX Board Architecture Table of Contents**](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD40xx-Platform-Board-Architecture#table-of-contents)  \
[**Return to AD40XX Platform Architecture Table of Contents**](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD40xx-Platform-Architecture)  \
__[Return to Data Storm DAQ Platform Table of Contents](https://github.com/ArrowElectronics/data-storm-daq/wiki#table-of-contents)__

<br>

<table><tr><td border="0"><i>Information on this site was obtained from</i></td><td>
<a href="https://wiki.analog.com/"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/></a></td></tr></table>

[AD4020]: <https://www.analog.com/en/products/ad4020.html>
[ADR4550]: <https://www.analog.com/en/products/adr4550.html>
[ADA4807-1]: <https://www.analog.com/en/products/ada4807-1.html>
[Intel Cyclone-V SoC]: <https://www.intel.com/content/www/us/en/products/programmable/soc/cyclone-v.html>
[AD4000BRMZ]: <https://www.analog.com/en/products/ad4000.html?doc=UG-1042.pdf> 
[AD4001BRMZ]: <https://www.analog.com/en/products/ad4001.html?doc=UG-1042.pdf> 
[AD4002BRMZ]: <https://www.analog.com/en/products/ad4002.html?doc=UG-1042.pdf>
[AD4003BRMZ]: <https://www.analog.com/en/products/ad4003.html?doc=UG-1042.pdf>
[AD4020BRMZ]: <https://www.analog.com/en/products/ad4020.html?doc=UG-1042.pdf> 
[ADR4550]: <https://www.analog.com/en/products/adr4550.html>
[ADA4807-1]: <https://www.analog.com/en/products/ada4807-1.html>


