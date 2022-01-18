## SPI Engine Execution FPGA Peripheral  
<!--  
<table>
<tr><td valign="top">
<p>The SPI Engine Execution peripheral forms the heart of the SPI Engine framework.<br> It is responsible for handling a SPI Engine control stream and translates it into low-level SPI bus transactions.</p>
</td><td>
<a href="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/spi_engine_execution.png" >
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/spi_engine_execution.png" width="800"  valign="top" align="middle" ></a>
</td></tr>
</table>
-->  
The SPI Engine Execution peripheral forms the heart of the SPI Engine framework.  It is responsible for handling an SPI Engine control stream and translates it into low-level SPI bus transactions. NOTE: here [`SPI Engine Execution_1`][1] is a modified version of the [SPI Engine Execution][8] HDL module specifically for the AD7606B. At SCLK > 40MHz, to ensure proper FPGA timing closure of the SDI data line, the `ONE_BIT_SHIFT` parameter was added. Setting `ONE_BIT_SHIFT=0` causes the SPI Engine Execution to work in its original HDL flow, while `ONE_BIT_SHIFT=1` ensures that the SDI logic captures data using`sclk` instead of the `trigger_rs` signal. This also captures `SD1` bit 0 live. This logic was added to ensure successful timing closure in the FPGA when sclk=50Mhz and the AD7606B is at full throughput of approximately 800ksps. HDL code details can be found at the link below.


<a href="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/spi_engine_execution.png" >
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/spi_engine_execution.png" width="400"  align="middle" hspace="100"></a> 
<br><br>
  

### Files  
| Name | Description |  
|:-----|:-------------|
| [spi_engine_execution_1.v][1] | Verilog source for the peripheral. |  
| [spi_engine_execution_v1_0_hw.tcl][3] | TCL script to generate _Platform Designer_ IP |

<!-- Reference links to help with table formatting -->      
[1]: 
 <https://github.com/ArrowElectronics/hdl/blob/R20.1_TE_DSD_1.0/library/axi_ad7616_06b/spi_engine_execution_1.v>

[2]: <https://github.com/ArrowElectronics/hdl/tree/R20.1_TE_DSD_1.0/library/spi_engine/spi_engine_execution/spi_engine_execution_ip.tcl>  

[3]: <https://github.com/ArrowElectronics/hdl/tree/R20.1_TE_DSD_1.0/library/spi_engine/spi_engine_execution/spi_engine_execution_v1_0_hw.tcl>  
[8]: <https://github.com/ArrowElectronics/hdl/tree/R20.1_TE_DSD_1.0/library/spi_engine/spi_engine_execution/spi_engine_execution.v>  
<br>  

### Configuration Parameters  

| Name | Description | Default |  
|:----|:----------|:------|  
| NUM_CS | Number of chip-select signals for the SPI bus (min: 1, max: 8) | 1 |
| DEFAULT_SPI_CFG | Reset configuration value for the [SPI Configuration Register][4] | 0 |
| DEFAULT_CLK_DIV | Reset configuration value for the [prescaler clock divider register][5] | 0 |
| DATA_WIDTH | Data width of the parallel data stream. Will define the transaction's granularity. Supported values: 8/16/24/32 | 8 |
| NUM_OF_SDI | Number of multiple SDI lines, (min: 1, max: 8) | 1 |
| SDI_DELAY | Internal delay for SDI data capture time closure, (min: 0, max: 3) | 0 |
| ONE_BIT_SHIFT | For getting one bit shifting for SDI data capture time closure required in some ADC for SCLK > 40Mhz   | 1 |

<!-- Reference links to help with table formatting -->
[4]: <https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7606B-Platform-FPGA-Architecture-SPI-Engine-Instruction-Set-Specification#spi-configuration-register>
[5]: <https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7606B-Platform-FPGA-Architecture-SPI-Engine-Instruction-Set-Specification#prescaler-configuration-register>  
  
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
[6]: <https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7606B-Platform-FPGA-Architecture-SPI-Engine-Control-Interface>  
[7]: <https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7606B-Platform-FPGA-Architecture-SPI-Engine-SPI-Bus-Interface>  
  
<br>  


## Theory of Operation  

The *SPI Engine Execution* module implements the physical access to the *SPI* bus. It implements a small but powerful programmable state machine that translates a *SPI Engine* command stream into low-level SPI bus access. 

Communication with a command stream generator happens via the ***ctrl*** interface and the low-level SPI access is handled on the **spi** interface. The **active** signal is asserted as long as the peripheral is busy executing incoming commands.

Internally, the *SPI Engine* execution module consists of an *instruction decoder* that translates the incoming commands into an internal control signal, a *multi-function counter and comparison unit* that is responsible for handling the timing, and a *shift register* which holds the received and transmitted *SPI* data.

The module has an optional programmable *pre-scaler* register that can be used to divide the external clock to the counter and comparison unit.  

<a href="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/spi_engine.PNG" >
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/spi_engine.PNG" width="700" hspace="150" align="bottom"  alt="SPI Engine"></a>  
<p align="center"><i><b>SPI Engine</i></b></p>

  

<br>

***
<br>

**[Return to AD7606B Platform FPGA Architecture](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7606B-Platform-FPGA-Architecture)**

**[Return to AD7606B FPGA axi_ad7606b Architecture](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7606B-Platform-FPGA-Architecture-axi_ad7606b)**
<br>

<table><tr><td border="0"><i>Information on this site was obtained from</i></td><td>
<a href="https://wiki.analog.com/"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/></a></td></tr></table>
