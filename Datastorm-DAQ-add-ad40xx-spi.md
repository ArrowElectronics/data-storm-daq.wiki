## Adding SPI for the EVAL-AD400x-FMCZ interface

The AD4000/AD4001/AD4002/AD4003/AD4020 family of evaluation boards enable quick, simplified evaluation of the AD4000 family of 16-/18-/20-bit, precision successive approximation register (SAR) analog-to-digital converters (ADCs). The AD4000/AD4001/AD4002/AD4003/AD4020 are low power, 16-bit/18-bit/20-bit, precision SAR ADCs that offer high performance with throughputs up to 2 MSPS (1.8 MSPS for the AD4020). The evaluation board demonstrates the performance of the AD4000/AD4001/AD4002/AD4003/AD4020 family of ADCs and provides a simplified interface for a variety of system applications.

The EVAL-AD4000FMCZ/EVAL-AD4001FMCZ/EVAL-AD4002FMCZ/EVAL-AD4003FMCZ/EVAL-AD4020FMCZ evaluation boards, accessible from the [EVAL-AD400x-FMCZ](https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/EVAL-AD400x-FMCZ.html) product page, are ideal for use with a field-programmable gate array (FPGA) mezzanine card (FMC) low pin count (LPC) connector.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/EVAL-AD400XFMCZ_bd.png" hspace="40" width="400" />

The EVAL board uses the SPI interface via the FMC connector to interface to the FPGA/SoC.

Analog Devices provides all the components needed for the ["SPI Engine"](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD40xx-Platform-FPGA-Architecture-SPI-Engine) which are added to the Quartus Library.

Follow these steps to add the SPI Engine to the GHRD:
1. [Open GHRD](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-open-GHRD)  
2. [Add SPI Engine IP](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-add-spi-ip)
3. [Modify Top Level HDL](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-modify-top)
4. [Compile Design](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-compile-design)



**[Next   - Modify the Linux Kernel](https://github.com/ArrowElectronics/data-storm-daq/wiki/Modify-the-Linux-Kernel)**

**[Return to Modify GHRD](https://github.com/ArrowElectronics/data-storm-daq/wiki/Modify-the-GHRD)**
