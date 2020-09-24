## Adding SPI for the EVAL-AD400x-FMCZ interface

The AD4000/AD4001/AD4002/AD4003/AD4020 family of evaluation boards enable quick, simplified evaluation of the AD4000 family of 16-/18-/20-bit, precision successive approximation register (SAR) analog-to-digital converters (ADCs). The AD4000/AD4001/AD4002/AD4003/AD4020 are low power, 16-bit/18-bit/20-bit, precision SAR ADCs that offer high performance with throughputs up to 2 MSPS (1.8 MSPS for the AD4020). The evaluation board demonstrates the performance of the AD4000/AD4001/AD4002/AD4003/AD4020 family of ADCs and provides a simplified interface for a variety of system applications.

The EVAL-AD4000FMCZ/EVAL-AD4001FMCZ/EVAL-AD4002FMCZ/EVAL-AD4003FMCZ/EVAL-AD4020FMCZ evaluation boards, accessible from the [EVAL-AD400x-FMCZ](https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/EVAL-AD400x-FMCZ.html) product page, are ideal for use with a field-programmable gate array ([FPGA](https://www.intel.com/content/www/us/en/products/programmable/fpga/new-to-fpgas/resource-center/overview.html)) mezzanine card (FMC) low pin count (LPC) connector.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/EVAL-AD400XFMCZ_bd.png" hspace="40" width="400" />

The EVAL board uses the SPI interface via the FMC connector to interface to the FPGA/SoC.

Analog Devices provides all the components needed for the ["SPI Engine"](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD40xx-Platform-FPGA-Architecture-SPI-Engine) which are added to the [Quartus](https://www.youtube.com/watch?v=Ah6XQUHTumo) Library.

The SPI Engine adds to the memory map and interrupt structure:

| __Periheral__ | __Address Offset__ | __Size (bytes)__ | __Attribute__ |
| --- | --- | --- | --- |
| sys_id | 0x1_0000 | 8 | Unique system ID |
| button_pio | 0x1_0020 | 16 | DIP switch input |
| dipsw_pio | 0x1_0030 | 16 | Push button input |
| led_pio | 0x1_0040 | 16 | LED output display |
| hdmi_dmac_0 | 0x9_0000 | 2K| HDMI DMA Controller |
| axi_hdmi_tx_0 | 0xA_0000 | 64K | HDMI Transmit IP |
| axi_spi_engine_0 | 0x4_0000 | 64K | SPI Engine |
| spi_dmac_0 | 0x5_0000 | 2K | SPI DMA Controller |


| __Periheral__ | __Interrupt Number__ | __Attribute__ |
| --- | --- | --- |
| jtag_uart | f2h_irq0/1[0] | JTAG UART |
| button_pio | f2h_irq0/1[1] | 1 push button (either level) |
| dipsw_pio | f2h_irq0/1[2] | 8 DIP switch inputs (falling edge) |
| hdmi_dmac_0 | f2h_irq0/1[4] | Video DMA Controller |
| spi_dmac_0 | f2h_irq0/1[5] | SPI DMA Controller |
| axi_spi_engine_0 | f2h_irq0/1[6] | SPI DMA Controller |


Follow these steps to add the SPI Engine to the GHRD:
1. [Open GHRD](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-open-GHRD)  
2. [Add SPI Engine IP](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-add-spi-ip)
3. [Modify Top Level HDL and Compile Design](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-modify-top)
  
<br>  

***



**[Next - Build Bootloader](https://github.com/ArrowElectronics/data-storm-daq/wiki/Bootloader)**

**[Return to Modify GHRD](https://github.com/ArrowElectronics/data-storm-daq/wiki/Modify-the-GHRD)**  
**[Return to Golden Hardware Reference Design](https://github.com/ArrowElectronics/data-storm-daq/wiki/Golden-Hardware-Reference-Design)**