# SPI Engine Interconnect FPGA Peripheral  
  
<a href="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/spi_engine_interconnect.png" >
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/spi_engine_interconnect.png" width="400"  valign="top" align="middle" hspace="100" ></a>  

The SPI Engine Interconnect module allows connecting multiple [SPI Engine Control Interface][1] masters to a single [SPI Engine Control Interface][1] slave. This enables multiple command stream generators to connect to a single [SPI Engine Execution module][2] and consequential give them access to the same SPI bus. The interconnect modules take care of properly arbitrating between the different command streams.

[1]: <https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7768‐1-Platform-FPGA-Architecture-SPI-Engine-Control-Interface>  
[3]: <https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7768‐1-Platform-FPGA-Architecture-SPI-Engine-Execution-Module>  

Combining multiple command stream generators in a design and connecting them to a single execution module allows for the creation of flexible and efficient designs using standard components.
<br>  

## Files  

| Name | Description |
|:----|:----|
| [spi_engine_interconnect.v][spi_ic] | Verilog source for the peripheral. |
| [spi_engine_interconnect_v1_0_hw.tcl][spi_hw] | TCL script to generate _Platform Designer_ IP |

  
[spi_ic]: <https://github.com/ArrowElectronics/hdl/tree/R20.1_TE_DSD_1.0/library/spi_engine/spi_engine_interconnect/spi_engine_interconnect.v>

[spi_ic_ip]: <https://github.com/ArrowElectronics/hdl/tree/R20.1_TE_DSD_1.0/library/spi_engine/spi_engine_interconnect/spi_engine_interconnect_ip.tcl>  

[spi_hw]: <https://github.com/ArrowElectronics/hdl/tree/R20.1_TE_DSD_1.0/library/spi_engine/spi_engine_interconnect/spi_engine_interconnect_v1_0_hw.tcl>   
 
<br>  

## Configuration Parameters  

| Name | Description | Default |
|:----:|:----|:----:|
| *DATA_WIDTH* | Data width of the parallel SDI/SDO data interfaces. | 8 |
| *NUM_OF_SDI* | Number of SDI lines on the physical SPI interface. | 1 |

<br>  

## Signal and Interface Pins  

| Name | Type | Description |
|:----|:----|:----|
| clk | Clock | A signals of the module are synchronous to this clock. |
| resetn | Synchronous active-low reset | Resets the internal state of the module. |
| s0_ctrl | [SPI Engine Control Interface][1] slave | Connects to the first control interface master |
| s1_ctrl | [SPI Engine Control Interface][1] slave | Connects to the second control interface master |
| m_ctrl | [SPI Engine Control Interface][1] master | Connects to the control interface slave |

<br>  

## Theory of Operation  


The *SPI Engine Interconnect* module has multiple [SPI Engine Control Interface][1] *slave* ports and a single [SPI Engine Control Interface][1] *master* port. It can be used to connect multiple command stream generators to a single command execution engine. Arbitration between the streams is done on a priority basis, streams with a lower index have higher priority. This means if commands are present on two streams arbitration will be granted to the one with the lower index. Once arbitration has been granted the port it was granted to stays in control until it sends a *SYNC* command. When the interconnect module sees a *SYNC* command arbitration will be re-evaluated after the SYNC command has been completed. This makes sure that once a *SPI* transaction consisting of multiple commands has been started it is able to complete without being interrupted by a higher priority stream.

<br>

***
<br>

**[Return to AD7768-1 Platform FPGA Architecture](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7768‐1-Platform-FPGA-Architecture)**  
[**Return to AD7768-1 Platform Architecture Table of Contents**](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7768-1-Platform-Architecture)  

<br>

<table><tr><td border="0"><i>Information on this site was obtained from</i></td><td>
<a href="https://wiki.analog.com/"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/></a></td></tr></table>
