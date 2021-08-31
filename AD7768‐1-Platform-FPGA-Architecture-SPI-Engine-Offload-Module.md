# SPI Engine Offload FPGA Peripheral  

<br>  

<a href="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/spi_engine_offload.png" >
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/spi_engine_offload.png" hspace="100" width="400" >
</a>  

<br><br> 
The _SPI Engine Offload_ peripheral enables storing a _SPI Engine_ command and _SDO_ data stream in a RAM or ROM module. The command stream is executed when the `trigger` signal is asserted. This allows the execution of SPI transactions with a very short delay in reaction to a event.

## Files 

| Name | Description |
|:---|:-----|
| [spi_engine_offload.v][1] | Verilog source for the peripheral. |
| [spi_engine_offload_hw.tcl][2] | TCL script to generate _Platform Designer_ IP for the peripheral|

[1]: <https://github.com/ArrowElectronics/hdl/tree/R20.1_TE_DSD_1.0/library/spi_engine/spi_engine_offload/spi_engine_offload.v>  
[2]: <https://github.com/ArrowElectronics/hdl/tree/R20.1_TE_DSD_1.0/library/spi_engine/spi_engine_offload/spi_engine_offload_hw.tcl>


## Configuration Parameters  

| Name | Description | Default |
|:---|:---|:----|
| `SPI_CLK_ASYNC` | If set to *1* the `ctrl_clk` and `spi_clk` are assumed to be asynchronous | 0 |
| `CMD_MEM_ADDR_WIDTH` | Configures the size of the command stream storage. The size is `2**CMD_MEM_ADDR_WIDTH` entries. |  4 |
| `SDO_MEM_ADDR_WIDTH` | Configures the size of the SDO data stream storage. The size is `2**SDO_MEM_ADDR_WIDTH` entries. |  4 |


## Signal and Interface Pins  


| Name | Type | Description |
|:---|:----|:----|
| `ctrl_clk` | Clock | The `spi_engine_offload_ctrl` signals are synchronous to this clock. |
| `spi_clk` | Clock | The `spi_engine_ctrl` signals, `offload_sdi` signals and trigger are synchronous to this clock. |
| `spi_resetn` | Synchronous active low reset | Resets the internal state machine of the core. |
| `trigger` | Input | When asserted the stored command and data stream is send out on the `spi_engine_ctrl` interface. |
| `spi_engine_offload_ctrl` | [SPI Engine Offload Control Interface][4] slave | Control interface which allows to re-program the stored command and SDO data stream. |
| `spi_engine_ctrl` | [SPI Engine Control Interface][5] master | SPI Engine Control stream that contains commands and data. |
| `offload_sdi` | Streaming AXI master | Output stream of the received SPI data |
 
<!-- Reference style links for the table above -->  
[4]: <https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7768‐1-Platform-FPGA-Architecture-SPI-Engine-Offload-Control-Interface>  
[5]: <https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7768‐1-Platform-FPGA-Architecture-SPI-Engine-Control-Interface> 

<br>  

<!-- TBD
### Theory of Operation  
-->  

***
<br>


[**Return to AD7768-1 Platform FPGA Architecture**](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7768‐1-Platform-FPGA-Architecture)  
[**Return to Platform Architecture Table of Contents**](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7768‐1-Platform-Architecture)  

<br>

<table><tr><td border="0"><i>Information on this site was obtained from</i></td><td>
<a href="https://wiki.analog.com/"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/></a></td></tr></table>
