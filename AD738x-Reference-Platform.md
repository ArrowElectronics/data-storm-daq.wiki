## Introduction

This document describes the DataStorm DAQ platform connected to an [EVAL-AD738x-FMCZ](https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/EVAL-AD738xFMCZ.html) card containing the AD7380/AD7381 device, and includes an example of how to initialize an AD738x device.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad738x/data_storm_daq_dk.png" width="1000" />


The AD738x family are a 16/14/12-bit pin-compatible family of dual simultaneous sampling, high speed, low power, successive approximation register (SAR) analog-to-digital converters (ADCs). The [AD7380](https://www.analog.com/en/products/ad7380.html), [AD7381](https://www.analog.com/en/products/ad7381.html) from AD738x family offer upto 4 MSPS throughputs with 16-bit and 14-bit resolution respectively. The conversion process and data acquisition use standard control
inputs allowing simple interfacing to microprocessors or digital signal processors (DSPs). The device is compatible with 1.8 V,2.5 V, and 3.3 V interfaces using the separate logic supply. An integrated on-chip oversampling block improves dynamic range and reduces noise at lower bandwidths. A buffered internal 2.5 V reference is included. Alternatively, an external reference up to 3.3 V can be used. The AD738X feature a resolution boost which enables ADC data resolution to be increased by 2 bit.


### Applications
  * Motor control position feedback
  * Motor control current sense
  * Sonar
  * Power quality
  * Erbium doped fiber amplifier (EDFA) applications
  * Data acquisition systems
  * I and Q demodulation 


### Supported Devices
  * [AD7380](https://www.analog.com/en/products/ad7380.html#product-overview)
  * [AD7381](https://www.analog.com/en/products/ad7381.html#product-overview)
  * [AD7383](https://www.analog.com/en/products/ad7383.html#product-overview)
  * [AD7384](https://www.analog.com/en/products/ad7384.html#product-overview)
  * [AD7386](https://www.analog.com/en/products/ad7386.html#product-overview)
  * [AD7387](https://www.analog.com/en/products/ad7387.html#product-overview)
  * [AD7388](https://www.analog.com/en/products/ad7388.html#product-overview)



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
* [no-OS] a bare metal driver with a example application 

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
[no-OS]: <https://github.com/ArrowElectronics/no-OS/tree/2021_R1>