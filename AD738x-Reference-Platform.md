## Introduction

This document describes the DataStorm DAQ platform connected to an [EVAL-AD738x-FMCZ](https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/EVAL-AD738xFMCZ.html) card containing the AD7380/AD7381 device, and includes an example of how to initialize an AD738x device.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/data_storm_daq_dk.png" width="900" />


The [AD738x](https://www.analog.com/en/products/ad7380.html) are The AD7380/AD7381 are a 16-bit and 14-bit pin-compatible
family of dual simultaneous sampling, high speed, low power,successive approximation register (SAR) analog-to-digital
converters (ADCs). The [AD7380](https://www.analog.com/en/products/ad7380.html), [AD7381](https://www.analog.com/en/products/ad7380.html) offer 4 MSPS throughputs. They incorporate ease of use features that reduce signal chain power consumption, reduce signal chain complexity, and enable higher channel density. The high-Z mode, coupled with a long acquisition phase, eliminates the need for a dedicated high power, high speed ADC driver, thus broadening the range of low power precision amplifiers that can drive these ADCs directly while still achieving optimum performance. The input span compression feature enables the ADC driver amplifier and the ADC to operate off common supply rails without the need for a negative supply while preserving the full ADC code range. The _serial peripheral interface (SPI)_ low clock rate requirement reduces the digital input/output power consumption, broadens processor options, and simplifies the task of sending data across digital isolation. 

The [AD738x](https://www.analog.com/en/products/ad7380.html)the AD7380/AD7381 are a 16-bit and 14-bit pin-compatible family of dual simultaneous sampling, high speed, low power, successive approximation register (SAR) analog-to-digital converters (ADCs) that operate from a 3.0 V to 3.6 V power
supply and feature throughput rates up to 4 MSPS. [ADA4807](https://www.analog.com/en/products/ada4807-2.html), a precision low power Application  [ADA4805](https://www.analog.com/en/products/ada4805-2.html)), a precision resistor network on a separate die along with discrete capacitors and resistors. The device solves many design challenges for a wide range of applications similar to AD738x, yet it still provides flexibility. It offers over 75% area savings compared to a discrete design (i.e. Increased channel density and reduced signal chain BOM) and reduces TTM.

### Applications
  * Motor control position feedback
  * Motor control current sense
  * Sonar
  * Power quality
  * Erbium doped fiber amplifier (EDFA) applications

### Supported Devices
  * [AD7380](https://www.analog.com/en/products/ad7380.html#product-overview)
  * [AD7381](https://www.analog.com/en/products/ad7380.html#product-overview)


### Evaluation Boards
  * [EVAL-AD738x-FMCZ](https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/EVAL-AD738xFMCZ.html)

A platform is typically comprised of:
* SoC FPGA SOM
* Carrier card with FMC LPC connector
* ADI&reg; FMC converter board

Example designs include:
* FPGA HDL code 
* Linux operating system
* Custom [IIO] Linux device drivers with [LibIIO] libraries  
* [IIO Oscilloscope], a Linux user space application 
* [IIOstream C] , a C code example for Linux and remote windows user space application 
* [Python script example] for Linux and other remote user space application 
* [Matlab toolbox example] for other platform user application
* [NO-OS] a bare metal driver with a example application 

Each platform is provided with a unique _Quick Start Guide_, ensuring a good out-of-box experience. Complete example design source code is provided in repositories. This includes source for Linux and FPGA HDL code. 


## User Guides for the following platforms are available below

* [AD738x Platform User Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD738x-Platform-User-Guide)

<br>  
  
***  
  
**[Return to Data Storm DAQ Wiki Home](https://github.com/ArrowElectronics/data-storm-daq/wiki)**  
**[Return to Table of Contents](https://github.com/ArrowElectronics/data-storm-daq/wiki#table-of-contents)**  
  
<br><br>  

<table><tr><td border="0"><i>Information on this site was obtained from</i></td><td>
<a href="https://wiki.analog.com/"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/></a></td></tr></table>

[IIO Oscilloscope]: <https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/iio-oscilloscope>
[IIO]: <https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/iio>
[LibIIO]: <https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/libiio>
[IIOstream C]: <https://github.com/ArrowElectronics/libiio/tree/2021_R1/examples>
[Python script example]: <https://github.com/ArrowElectronics/pyadi-iio/tree/2021_R1>
[Matlab toolbox example]: <https://github.com/ArrowElectronics/libiio-matlab/tree/2021_R1>
[NO-OS]: <https://github.com/ArrowElectronics/no-OS/tree/2021_R1>