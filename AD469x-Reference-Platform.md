## Introduction

This document describes the DataStorm DAQ Platform when connected to a [EVAL-AD4696-FMCZ] board containing the [AD469x] device, and includes an example of how to initialize it.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad469x/ad469x_dk.jpg"  width="900" />

The [AD469x] are compact, high accuracy, low power, 16-channel, 16-bit, 500kSPS/1 MSPS, multiplexed input precision successive approximation register (SAR) analog-to-digital converters (ADC) with Easy Drive features and extensive digital functionality.
The [AD469x] feature a true 16-bit SAR ADC core with no missing codes, a 16-channel, low crosstalk multiplexer, a flexible channel sequencer, overvoltage protection clamp circuits on each analog input, on-chip oversampling and decimation, threshold detection and alert indicators, and an
autonomous conversion (autocycle) mode.

The [AD469x] include features that simplify the design requirements of peripheral circuitry and facilitate high performance data acquisition system designs with low power consumption and high channel density. These features include the following: :

* 16-bit SAR ADC core with no missing codes.
* 16 multiplexed analog inputs with low crosstalk multiplexer.
* Flexible channel sequencing modes.
* Autocycle mode for performing conversions autonomously.
* First-order offset and gain correction for each analog input.
* Programmable threshold detection for each analog input.
* Oversampling and decimation options for each analog input.

## Applications

   * Photodiode monitoring
   * Medical instrumentation
   * Vital signs monitoring
   * Electronic test and measurement
   * Automated test equipment
   * Instrumentation and process control
   * Battery-powered equipment

## Supported Devices
   * [AD4695](https://www.analog.com/en/products/ad4695.html#product-overview)
   * [AD4696](https://www.analog.com/en/products/ad4696.html#product-overview)

## Evaluation Boards

   * [EVAL-AD4696-FMCZ]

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

* [AD469x Platform User Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD469x-Platform-User-Guide)

<br>  

***
**[Return to Data Storm DAQ Wiki Home](https://github.com/ArrowElectronics/data-storm-daq/wiki)**  
**[Return to Table of Contents](https://github.com/ArrowElectronics/data-storm-daq/wiki#table-of-contents)** 

<br><br> 

<table><tr><td border="0"><i>Information on this site was obtained from</i></td><td>
<a href="https://wiki.analog.com/"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/></a></td></tr></table>

[AD469x]: <https://www.analog.com/en/products/ad4696.html>
[EVAL-AD469x-FMCZ]: <https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/eval-ad4696.html>
[EVAL-AD4696-FMCZ]: <https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/eval-ad4696.html>
[IIO Oscilloscope]: <https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/iio-oscilloscope>
[IIO]: <https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/iio>
[LibIIO]: <https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/libiio>
[IIOstream C]: <https://github.com/ArrowElectronics/libiio/tree/2021_R1/examples>
[Python script example]: <https://github.com/ArrowElectronics/pyadi-iio/tree/2021_R1>
[Matlab toolbox example]: <https://github.com/ArrowElectronics/libiio-matlab/tree/2021_R1>
[no-OS]: <https://github.com/ArrowElectronics/no-OS/tree/2021_R1>
