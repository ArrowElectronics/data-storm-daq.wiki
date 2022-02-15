## SPI Engine Execution FPGA Peripheral  
<!--  
<table>
<tr><td valign="top">
<p>The SPI Engine Execution Module peripheral forms the heart of the SPI Engine framework.<br> It is responsible for handling a SPI Engine control stream and translates it into low-level SPI bus transactions.</p>
</td><td>
<a href="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad738x/spi_engine_execution_1.png" >
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad738x/spi_engine_execution_1.png" width="800"  valign="top" align="middle" ></a>
</td></tr>
</table>
-->  
The SPI Engine Execution peripheral forms the heart of the SPI Engine framework.  It is responsible for handling a SPI Engine control stream and translates it into low-level SPI bus transactions.

<a href="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad738x/spi_engine_execution_1.png" >
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad738x/spi_engine_execution_1.png" width="400"  align="middle" hspace="100"></a> 
<br><br>
  

### Files  
| Name | Description |  
|:-----|:-------------|
| [spi_engine_execution_1.v][1] | Verilog source for the peripheral. |  
| [spi_engine_execution_v1_1_hw.tcl][3] | TCL script to generate _Platform Designer_ IP |

<!-- Reference links to help with table formatting -->      
[1]: 
 <https://github.com/ArrowElectronics/hdl/tree/R20.1_TE_DSD_1.0/library/spi_engine/spi_engine_execution_1/spi_engine_execution_1.v>
[8]: 
 <https://github.com/ArrowElectronics/hdl/tree/R20.1_TE_DSD_1.0/library/spi_engine/spi_engine_execution/spi_engine_execution.v>

[2]: <https://github.com/ArrowElectronics/hdl/tree/R20.1_TE_DSD_1.0/library/spi_engine/spi_engine_execution_1/spi_engine_execution_ip.tcl>  

[3]: <https://github.com/ArrowElectronics/hdl/tree/R20.1_TE_DSD_1.0/library/spi_engine/spi_engine_execution_1/spi_engine_execution_v1_1_hw.tcl>  
  
<br>  

### Configuration Parameters  

| Name | Description | Default |  
|:----|:----------|:------|  
| NUM_CS | Number of chip-select signals for the SPI bus (min: 1, max: 8) | 1 |
| DEFAULT_SPI_CFG | Reset configuration value for the [SPI Configuration Register][4] | 0 |
| DEFAULT_CLK_DIV | Reset configuration value for the [prescaler clock divider register][5] | 0 |
| DATA_WIDTH | Data width of the parallel data stream. Will define the transaction's granularity. Supported values: 8/16/24/32 | 8 |
| NUM_OF_SDI | Number of multiple SDI lines, (min: 1, max: 8) | 1 |

<!-- Reference links to help with table formatting -->
[4]: <https://github.com/ArrowElectronics/data-storm-daq/wiki/AD469x-Platform-FPGA-Architecture-SPI-Engine-Instruction-Set-Specification#spi-configuration-register>
[5]: <https://github.com/ArrowElectronics/data-storm-daq/wiki/AD469x-Platform-FPGA-Architecture-SPI-Engine-Instruction-Set-Specification#prescaler-configuration-register>  
  
<br>  


## Signal and Interface Pins  

| Name | Type | Description |  
|:----|:----------|:------|  
| clk | Clock | All other signals are synchronous to this clock. |
| resetn | Synchronous active-low reset | Resets the internal state machine of the core. |
| active | Output | Indicates whether the peripheral is currently active and processing commands. |
| ctrl | [SPI Engine Control Interface][6] slave | SPI Engine Control stream that contains commands and data for the execution module. |
| spi | [SPI bus interface][7] master | Low-level SPI bus interface that is controlled by peripheral. |

<!-- Reference links to help with table formatting-->
[6]: <https://github.com/ArrowElectronics/data-storm-daq/wiki/AD469x-Platform-FPGA-Architecture-SPI-Engine-Control-Interface>  
[7]: <https://github.com/ArrowElectronics/data-storm-daq/wiki/AD469x-Platform-FPGA-Architecture-SPI-Engine-SPI-Bus-Interface>  
  
<br>  


## Theory of Operation  

The SPI Engine Execution Module  module implements the physical access to the *SPI* bus. It implements a small but powerful programmable state machine that translates a *SPI Engine* command stream into low-level SPI bus access. 

Communication with a command stream generator happens via the ***ctrl*** interface and the low-level SPI access is handled on the **spi** interface. The **active** signal is asserted as long as the peripheral is busy executing incoming commands.

Internally, the *SPI Engine* execution module consists of an *instruction decoder* that translates the incoming commands into an internal control signal, a *multi-function counter and comparison unit* that is responsible for handling the timing, and a *shift register* which holds the received and transmitted *SPI* data.

The module has an optional programmable *pre-scaler* register that can be used to divide the external clock to the counter and comparison unit.
<br>
<br>
_Note_ : The AD463x design uses The [*SPI Engine Execution Module_1*][1] which is the modified version of [*SPI Engine Execution*][8]. In the `SPI Engine Execution Module` the `sdi` data is captured at internal `trigger_rs` pulse high at `clk` rising edge. The data capture timing parameter is satisfied for `sclk < 50Mhz`. For sclk > 50Mhz, in case of AD463x `sclk=80Mhz` the sdi data is captured at rising edge of sclk and shifted internally in register, also  the last sdi bit is captures live in a combinational logic to meet timing parameter. This design modification is controlled by a localparam `ONE_BIT_SHIFT` defined in [*SPI Engine Execution Module_1*][1]. For details refer HDL file in link above.

<a href="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad738x/spi_engine_1.png" >
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad738x/spi_engine_1.png" width="700" hspace="150" align="bottom"  alt="SPI Engine"></a>  
<p align="center"><i><b>SPI Engine</i></b></p>

_Note_ : Blue colour represents addition & red represents deletion for modification done in SPI Engine Execution Module for AD463x.

  

<br>

***
<br>

**[Return to AD463x Platform FPGA Architecture](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD463x-Platform-FPGA-Architecture)**

<br>

<table><tr><td border="0"><i>Information on this site was obtained from</i></td><td>
<a href="https://wiki.analog.com/"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/></a></td></tr></table>
