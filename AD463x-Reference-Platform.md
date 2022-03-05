## Introduction

This document describes the DataStorm DAQ Platform when connected to a [EVAL-AD4630-24FMCZ] board containing the [AD4630-24] device, and includes an example of how to initialize it.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad463x/ad463x_platform_user_guide.png"  width="900" />

The [AD4630-24] is a two-channel, simultaneous sampling, Easy Drive, 2 MSPS successive approximation register (SAR) analog-to-digital converter (ADC).
The [AD4630-24] low power, 24-bit, 2-channel, 24-bit precision SAR ADC that supports up to 2 MSPS per channel. The evaluation board demonstrates the performance of the AD4630-24 and provides a configurable analog front end (AFE) for a variety of system applications.

The [AD4630-24] include features that simplify the design requirements of peripheral circuitry and facilitate high performance data acquisition system designs with low power consumption and high channel density. These features include the following:

* 24-bit SAR ADC core with no missing codes.
* On-board voltage reference, clock source, and ADC drivers.
* Versatile analog signal conditioning circuitry.
* Compatible with other off-the-shelf controller boards.

## Applications

   * Automatic test equipment
   * Medical instrumentation
   * Digital control loops
   * Electronic test and measurement
   * Seismology
   * Semiconductor manufacturing
   * Scientific instrumentation

## Supported Devices
   * [AD4630-24]

## Evaluation Boards

   * [EVAL-AD4630-24FMCZ]

<br>

A platform is typically comprised of:
* Carrier card with SoC FPGA and FMC LPC connector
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

The following platforms are available

* [AD463x Platform User Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD463x-Platform-User-Guide)

<br>  

***
**[Return to Data Storm DAQ Wiki Home](https://github.com/ArrowElectronics/data-storm-daq/wiki)**  
**[Return to Table of Contents](https://github.com/ArrowElectronics/data-storm-daq/wiki#table-of-contents)** 

<br><br> 

<table><tr><td border="0"><i>Information on this site was obtained from</i></td><td>
<a href="https://wiki.analog.com/"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/></a></td></tr></table>

[AD4630-24]: <https://www.analog.com/en/products/AD4630-24.html>
[EVAL-AD4630-24FMCZ]: <https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/EVAL-AD4630-24.html#eb-overview>
[IIO Oscilloscope]: <https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/iio-oscilloscope>
[IIO]: <https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/iio>
[LibIIO]: <https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/libiio>
[IIOstream C]: <https://github.com/ArrowElectronics/libiio/tree/2021_R1/examples>
[Python script example]: <https://github.com/ArrowElectronics/pyadi-iio/tree/2021_R1>
[Matlab toolbox example]: <https://github.com/ArrowElectronics/libiio-matlab/tree/2021_R1>
[no-OS]: <https://github.com/ArrowElectronics/no-OS/tree/2021_R1>
