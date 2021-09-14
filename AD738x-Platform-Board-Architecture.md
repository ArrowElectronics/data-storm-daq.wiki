
# Table of Contents

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_1.png" valign="middle" />  [DataStorm DAQ (Trenz Cyclone-V SoC Development Kit (TEI0022))](#datastorm-daq-trenz-cyclone-v-soc-development-kit-pn-tei0022)

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_2.png" valign="middle" />  [Analog Devices EVAL-AD738x-FMCZ  Development Board](#analog-devices-ad738x-development-board)  
 
<br>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad738x/ad738x_platform_n.png" width="800" hspace="40"/>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad738x/ad738x_platform_bd.png" width="800"/>

The AD738x Platform uses 2 boards. The Cyclone-V SoC Development Kit, and the EVAL-AD738x-FMCZ board connects via an FMC interface.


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

## [Analog Devices AD738x Development Board](https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/eval-ad738xfmcz.html)

The AD7380/AD7381 are respectively 16-bit/14-bit pin-compatible family of dual simultaneous sampling, high speed, low power, successive approximation register (SAR) analog-to-digital converters (ADCs) that operate from a 3.0 V to 3.6 V power supply and feature throughput rates up to 4 MSPS. 

The EVAL-AD738x-FMCZ is an evaluation board that allows the user to evaluate the features of the ADC.

Full specifications on the AD738x are available in the product data sheet, which should be consulted in conjunction with this user guide when working with the evaluation board.

Full descriptions of these products are available in their respective data sheets, which must be consulted when using the corresponding evaluation board. 

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad738x/eval-ad738x-fmcz_n.png" width="1100" hspace="40"/>

<br><br>
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_1.png" valign="middle" /> AD738x - dual simultaneous sampling, high speed, low power,(SAR) analog-to-digital converters (ADCs).                                                                                                    
  Note : This design is with reference with [AD7380&reg;]/[AD7381&reg;] , But design can be applicable to other [supported AD738x](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD738x-Reference-Platform#supported-devices) ADC.  
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_2.png" valign="middle" /> [ADA4896] - unity gain stable, low noise, rail-to-rail output, high speed voltage feedback amplifiers for AIN inputs.                                                                                          
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_3.png" valign="middle" /> [ADM660A] - Charge-pump voltage converter for +2.5V supply to AIN inputs amplifier.                                                                                                                       
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_4.png" valign="middle" /> [ADP7182] - CMOS, Low Dropout Linear LDO for +2.5V Voltage supply.                                                                                                                                          
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_5.png" valign="middle" /> [ADP166A] - Very low quiescent current, low dropout, linear regulator for +3.3V VCC.                                                                                                                             
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_6.png" valign="middle" /> [ADP7104] - CMOS, Low Dropout Linear LDO for +5V Voltage supply.                                                                                                                                      
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_7.png" valign="middle" /> [ADA4807] - CMOS,  low power, low noise, rail-to-rail voltage feedback amplifier for generating VCM .   
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_8.png" valign="middle" /> [ADR4533] - CMOS, high precision, low power, low noise voltage references for +3.3V supply.                                                                                                              
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dot_9.png" valign="middle" /> EEPROM   


### Analog Devices AD738x Block Diagram


The block diagram of the EVAL-AD738x-FMCZ&reg; Eval board (below) shows the major components.  Each analog input has the option of using the ADA4896 amplifier with a gain of 1 or bypassing it using jumpers. conversion results from the AD738x are communicated to the FPGA via the FMC-LPC connector using 2 source synchronous serial streams (SDI) of SPI . SPI interface  is also used for Control functions.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad738x/eval-ad738x_bd.png" hspace="40" width="500" />

<br>

The AD7380/AD7381 are a respectively 16-bit/14-bit pin-compatible family of dual simultaneous sampling, high speed, low power, successive approximation register (SAR) analog-to-digital converters (ADCs). It incorporates the [ADA4896] rail-to-rail output amplifier with Gain=1 to buffer the input signals before applying them to the ADC inputs. VCC is supplied though [ADP7182] regulator and external reference voltage of +3.3V can be given through [ADP166A]. The AD738x expects the input signals in range between GND and VCC ,differential input full voltage swing equal to Vref. However, the EVAL-AD738x-FMCZ board is set up to use the [ADA4807] buffers which offset the inputs by VCM. A VCM of (Vref=+3.3V)/2 from [ADR4533] and goes through unity gain voltage follower [ADA4807] as seen below. This means that the user is expected to provide a true differential input centered at GND, and the VCM takes care of shifting it up.

By default, Ext Vref  is set to position B.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad738x/ad738x_vcom.PNG" hspace="40" width="800" />

***
  
[**Return to AD738x Board Architecture Table of Contents**](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD738x-Platform-Board-Architecture#table-of-contents)  \
[**Return to AD738x Platform Architecture Table of Contents**](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD738x-Platform-Architecture)  \
__[Return to Data Storm DAQ Platform Table of Contents](https://github.com/ArrowElectronics/data-storm-daq/wiki#table-of-contents)__

<br>  

<table><tr><td border="0"><i>Information on this site was obtained from</i></td><td>
<a href="https://wiki.analog.com/"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/></a></td></tr></table>

[AD7380&reg;]: <https://www.analog.com/en/products/ad7380.html>
[AD7381&reg;]: <https://www.analog.com/en/products/ad7381.html>
[ADA4896]: <https://www.analog.com/en/products/ada4896-2.html>
[ADM660A]: <https://www.analog.com/en/products/adm660.html>
[ADP7182]: <https://www.analog.com/en/products/adp7182.html>
[ADP166A]: <https://www.analog.com/en/products/adp166.html#product-overview>
[ADP7104]: <https://www.analog.com/en/products/adp7104.html>
[ADA4807]: <https://www.analog.com/en/products/ada4807-1.html>
[ADR4533]: <https://www.analog.com/en/products/adr4533.html>
