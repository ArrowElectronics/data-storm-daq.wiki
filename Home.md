# Arrow Data Storm DAQ Development Platform featuring technology from Analog Devices & Intel PSG

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/CycloneV-AD40xx.jpg" width="800" />


# Table of Contents
1. [Introduction](#introduction)
2. [Developer Resources](#developer-resources)
3. [Reference Designs](#reference-designs)
4. [IIO Oscilloscope&trade;](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/iio-oscilloscope)

5. [IIO](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/iio)
6. [LibIIO&trade;](https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/libiio)
7. [Terms of Use](#terms-of-use)

## Introduction
This document describes the No-OS software used to control the AD4003 part and includes an example of how to initialize a AD4003 part.


The [AD4003&trade;](https://www.analog.com/en/products/ad4003.html)/[AD4007&trade;](https://www.analog.com/en/products/ad4007.html)/[AD4011&trade;](https://www.analog.com/en/products/ad4011.html)/[AD4020&trade;](https://www.analog.com/en/products/ad4020.html) are low noise, low power, high speed, 18-bit, precision successive approximation register (SAR) analog-to-digital converters (ADCs). The AD4003&trade;, adi>AD4007&trade;, and adi>AD4011&trade; offer 2 MSPS, 1 MSPS, and 500 kSPS throughputs, respectively. They incorporate ease of use features that reduce signal chain power consumption, reduce signal chain complexity, and enable higher channel density. The high-Z mode, coupled with a long acquisition phase, eliminates the need for a dedicated high power, high speed ADC driver, thus broadening the range of low power precision amplifiers that can drive these ADCs directly while still achieving optimum performance. The input span compression feature enables the ADC driver amplifier and the ADC to operate off common supply rails without the need for a negative supply while preserving the full ADC code range. The low serial peripheral interface (SPI) clock rate requirement reduces the digital input/output power consumption, broadens processor options, and simplifies the task of sending data across digital isolation. 

The [ADAQ4003&trade;](https://www.analog.com/en/products/adaq4003.html) is an 18/20-bit precision data acquisition sub-system SiP design on a laminate that includes the AD4003&trade; ADC with a fully differential driver the [ADA4945&trade;](https://www.analog.com/en/products/ada4945-1.html), a reference buffer (the [ADA4807&trade;](https://www.analog.com/en/products/ada4807-1.html)), a precision resistor iPassive network on a separate die along with discrete capacitors and resistors. The device solves many design challenges for a wide range of applications similar to AD400x, yet it still provides the flexibility. It offers over 75% area savings compared to discrete design (i.e. Increased channel density and reduced signal chain BOM) and reduces TTM.

### Applications
  * Automatic test equipment
  * Machine automation
  * Medical equipment
  * Battery-powered equipment
  * Precision data acquisition systems 

### Supported Devices
  * [AD4003&trade;](https://www.analog.com/en/products/ad4003.html)
  * [AD4007&trade;](https://www.analog.com/en/products/ad4007.html)
  * [AD4011&trade;](https://www.analog.com/en/products/ad4011.html)
  * [AD4020&trade;](https://www.analog.com/en/products/ad4020.html)
  * [ADAQ4003&trade;](https://www.analog.com/en/products/adaq4003.html)


### Evaluation Boards
  * [EVAL-AD400x-FMCZ&trade;](https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/EVAL-AD400x-FMCZ.html#eb-overview)

A platform is typically comprised of:
* SoC FPGA SOM
* Carrier card with FMC HPC connector
* ADI&reg; FMC converter board

Example designs include:
* FPGA HDL code 
* Linux operating system
* Custom IIO Linux device drivers  
* IIO Oscilloscope&trade;, a Linux user space application 

Each platform is provided with a unique _Quick Start Guide_, ensuring a good out-of-box experience. Complete example design source code is provided in repositories. This includes source for Linux and FPGA HDL code. 

All examples are based on original content provided by Analog Devices&reg; and Intel PSG&reg;. 

## Developer Resources

Developers who are creating a design need many documents to get the necessary information to build a design.

1. [Board Block Diagrams](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD40xx-Platform-block-diagrams)
2. [Board Schematics](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD40xx-Platform-schematics)
3. [Connector Pinout](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD40xx-Platform-fmc-pinout)
4. [TEI0022 Technical Reference Manual](https://wiki.trenz-electronic.de/display/PD/TEI0022+TRM)

<br><br>
## Reference Designs
The following platforms are available

* [AD40xx/ADAQ40xx Platform User Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD40xx-Platform-User-Guide)


  
#### [Next- XXXX](https://github.com/ArrowElectronics/data-storm-daq/wiki)
#### [Return to Table of Contents](https://github.com/ArrowElectronics/data-storm-daq/wiki#table-of-contents)
#### [Return to Top of Page](https://github.com/ArrowElectronics/data-storm-daq/wiki)
  
<br><br>  

<table><tr><td border="0"><i>Information on this site was obtained from</i></td><td>
<a href="https://wiki.analog.com/"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/></a></td></tr></table>
