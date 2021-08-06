This document describes the DataStorm DAQ platform connected to an EVAL-ADRV9002NP/W1/PCBZ (or, EVAL-ADRV9002NP/W2/PCBZ) card containing the ADRV9002 device supporting RF frequency range of 30MHz to 3GHz (or, 3GHz to 6 GHz).

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/adrv9002/adrv9002_platform.png" width="900" />

The ADRV9002NP/W1/PCBZ and ADRV9002NP/W2/PCBZ are radio cards designed to showcase the ADRV9002, dual-channel Narrow/Wide-band RF transceiver. The radio cards provide a 2x2 transceiver platform for device evaluation. All peripherals necessary for the radio card to operate include high efficiency power circuit board, and a high-performance clocking/MCS distribution included on the radio board. Connecting one of the radio cards with the DataStorm DAQ Platform board through the FMC connector forms a complete evaluation platform for the ADRV9002.

The ADRV9002 RF Transceiver is the industry’s first high performance highly integrated transceiver IC that operates from 30 MHz to 6 GHz, capable of handling narrow band and/or wideband signals from 12 kHz to 40 MHz.

The transceiver consists of direct conversion signal paths with state-of-the-art noise figure and linearity. Each complete receiver and
transmitter sub-system includes DC offset correction, quadrature error correction, and programmable digital filters, eliminating the need
for these functions in the digital baseband. In addition, several auxiliary functions such as an auxiliary ADC, auxiliary DACs, and GPIOs
are integrated to provide additional monitoring and control capability.

The fully integrated phase locked loops (PLLs) provide high performance, low power fractional-N frequency synthesis for the transmitter,
receiver, and clock sections. Careful design and layout techniques have been implemented to provide the isolation demanded in high
performance Mobile Radio applications.
All VCO and loop filter components are integrated to minimize the external component count. The LOs have flexible configuration
options and include fast lock modes.

The fully integrated low power digital predistortion (DPD) is supported by the ADRV9002. It can linearize wideband signals as well as it has
been optimized for narrowband type signals to enable linearization of high efficiency power amplifiers. In use cases where the integrated
DPD is used, main receivers are used as a power amplifier observation path.

The ADRV9002 supports the reception and transmission of channels up to 40 MHz bandwidth. Standard sample rates of 24 kHz
(typically for narrowband FM waveforms), 144 kHz and 288 kHz (typically for TETRA signals), and 1.92 MHz, 3.84 MHz, 7.68 MHz,
15.36 MHz, 23.04 MHz, 30.72 MHz, and 61.44 MHz (typically for LTE signals) are available.

### Applications
  * Mission critical communications
  * Very high frequency (VHF), ultrahigh frequency (UHF), and cellular to 6 GHz
  * Time division duplexing (TDD) and frequency division duplexing (FDD) applications

### Supported Devices
  * [ADRV9002](https://www.analog.com/en/products/ADRV9002.html)

### Evaluation Boards
  * [EVAL-ADRV9002NP/W1/PCBZ](https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/eval-adrv9002.html)
  * [EVAL-ADRV9002NP/W2/PCBZ](https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/eval-adrv9002.html)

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

* [ADRV9002 Platform User Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/ADRV9002-Platform-User-Guide)


<br>  

***
  
__[Return to ADRV9002 Reference Platform](https://github.com/ArrowElectronics/data-storm-daq/wiki/ADRV9002-Reference-Platform)__\
__[Return to Arrow Data Storm DAQ Platforms Home](https://github.com/ArrowElectronics/data-storm-daq/wiki#arrow-high-speed-converter-platforms-featuring-technology-from-analog-devices--intel-psg)__\
__[Return to Data Storm DAQ Table of Contents](https://github.com/ArrowElectronics/data-storm-daq/wiki#table-of-contents)__

[IIO Oscilloscope]:<https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/iio-oscilloscope>
[IIO]:<https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/iio>
[LibIIO]:<https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/libiio>
[IIOstream C]: <https://github.com/ArrowElectronics/libiio/tree/2021_R1/examples>
[Python script example]: <https://github.com/ArrowElectronics/pyadi-iio/tree/2021_R1>
[Matlab toolbox example]: <https://github.com/ArrowElectronics/libiio-matlab/tree/2021_R1>
[NO-OS]: <https://github.com/ArrowElectronics/no-OS/tree/2021_R1>
