# Sigma-Delta SPI Util FPGA Peripheral  
<br>

<a href="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/util_sigma_delta_spi.png" >
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/util_sigma_delta_spi.png" hspace="250">
</a>  
<br><br><br>  


ADCs from the Analog Devices _Sigma-Delta_ converter family use a low-level communication protocol that multiplexes the SPI bus MISO signal and the _data ready_ interrupt signal over the same physical wire (_DOUT_/_RDY_). The _Sigma-Delta SPI Util_ peripheral can be used to de-multiplex these signals inside an FPGA.

<br>

## Files 

| File | Description |
|:---|:----|
| [util_sigma_delta_spi.v][1] | Verilog source for the peripheral |
| [util_sigma_delta_spi_hw.tcl][2] | TCL script to generate the Platform Designer IP project for the peripheral |  

[1]: <https://github.com/ArrowElectronics/hdl/blob/R18.1_TE_DSD_1.0/library/util_sigma_delta_spi/util_sigma_delta_spi.v>  
[2]: <https://>  
<br>  

## Configuration Parameters  

| Name | Description | Default |  
|:---|:----|:----|
| `IDLE_TIMEOUT` | Number of clock cycles after SPI bus activity before data ready is detected. | 63 |
| `CS_PIN` | Chip-select pin used for the Sigma-Delta converter. | 0 |
| `NUM_CS` | Number of total chip-select pins on the SPI bus. | 2 |

## Signal and Interface Pins  

| Signal | Type | Description |
|:---|:----|:-----|
| `clk` | Clock | All other signals are synchronous to this clock. |
| `resetn` | Synchronous active low reset | Resets the internal state machine of the core. |
| `spi_active` | Input | Indicates whether a SPI transaction is active on the SPI bus. (Active high). |
| `data_ready` | Output | Indicates when a data ready condition is detected. (Active high). |
| `s_spi` | [SPI bus interface][3] slave | SPI bus interface connected to the upstream SPI controller. |
| `m_spi` | [SPI bus interface][3] master | SPI bus interface connected to the downstream SPI bus. |  

[3]: <https://github.com/ArrowElectronics/data-storm-daq/wiki/AD40xx-Platform-FPGA-Architecture-SPI-Engine-SPI-Bus-Interface>  
<br>  

## Theory of Operation  

The _Sigma-Delta Util_ Peripheral monitors the SPI bus that is connected to the `s_spi` interface for the converter's data-ready condition. The `m_spi` interface is directly connected to the `s_spi` interface. In a typical configuration the `s_spi` interface is connected to a SPI controller and the `m_spi` interface is connected to external SPI bus pins.

The `data_ready` signal level is active high, and will be asserted as long as the data ready condition is detected. It can, for example, be connected to an interrupt controller to start an interrupt-service routine that will read the converted data sample from the ADC, or it can be connected to an HDL block like the [SPI Engine Offload](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD40xx-Platform-FPGA-Architecture-SPI-Engine-Offload-Module) block that will generate a SPI transaction to read the converted signal.

The _data ready_ condition is only detected if the _chip-select_ signal that is connected to the converter is asserted, and the `spi_active` signal is de-asserted, and both signals have been in that state for at least `IDLE_TIMEOUT` clock cycles. The timeout is used to avoid spurious signal detection and the `IDLE_TIMEOUT` parameter should be configured so that the period it takes to complete `IDLE_TIMEOUT` clock cycles with the `clk` clock is larger than the _CS falling edge to DOUT/RDY active time_ and _SCLK inactive edge to DOUT/RDY high/low_ as specified in the datasheet for the converter.

## Supported Devices  
***Do we want to list these as they were pointing to analog.com product pages, or change the links to the arrow.com product page?  First one is done as an example of the two options***

  * [AD7172-2](http://www.analog.com/AD7172-2)
  * [AD7172-2](https://www.arrow.com/en/products/ad7172-2bruz/analog-devices)
  * [AD7173-8](http://www.analog.com/AD7173-8)
  * [AD7175-2](http://www.analog.com/AD7175-2)
  * [AD7176-2](http://www.analog.com/AD7176-2)
  * [AD7190](http://www.analog.com/AD7190)
  * [AD7192](http://www.analog.com/AD7192)
  * [AD7195](http://www.analog.com/AD7195)
  * [AD7780](http://www.analog.com/AD7780)
  * [AD7785](http://www.analog.com/AD7785)
  * [AD7787](http://www.analog.com/AD7787)
  * [AD7788](http://www.analog.com/AD7788)
  * [AD7789](http://www.analog.com/AD7789)
  * [AD7790](http://www.analog.com/AD7790)
  * [AD7791](http://www.analog.com/AD7791)
  * [AD7792](http://www.analog.com/AD7792)
  * [AD7793](http://www.analog.com/AD7793)
  * [AD7794](http://www.analog.com/AD7794)
  * [AD7795](http://www.analog.com/AD7795)
  * [AD7796](http://www.analog.com/AD7796)
  * [AD7797](http://www.analog.com/AD7791)
  * [AD7798](http://www.analog.com/AD7798)
  * [AD7799](http://www.analog.com/AD7799)

<br><br>


[**Back to AD40XX Platform FPGA Architecture**](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD40xx-Platform-FPGA-Architecture)  

[**Return to Platform Architecture Table of Contents**](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD40xx-Platform-Architecture)  