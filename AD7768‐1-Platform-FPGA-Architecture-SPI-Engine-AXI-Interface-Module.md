# AXI SPI Engine FPGA Peripheral  
<br>  

<a href="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/spi_engine_axi.png" >
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/axi_spi_engine.png" hspace="100" width="400">
</a>  
<br><br><br>  
  
The _AXI SPI Engine_ peripheral allows asynchronous interrupt-driven memory-mapped access to a _SPI Engine Control Interface_. This is typically used in combination with a software program to dynamically generate SPI transactions.

The peripheral has also support for providing memory-mapped access to one or more [offload](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7768‐1-Platform-FPGA-Architecture-SPI-Engine-Offload-Module) cores and changes its content dynamically at runtime.

## Files  

| Name | Description |  
|:---|:----|  
| [axi_spi_engine.v][1] | Verilog source for the peripheral. |
| [axi_spi_engine_hw.tcl][2] | TCL script to generate the _Quartus Prime_ Platform Designer project for the peripheral. |

<!-- Reference style links for table above-->  
[1]:  <https://github.com/ArrowElectronics/hdl/tree/R20.1_TE_DSD_1.0/library/spi_engine/axi_spi_engine/axi_spi_engine.v>  
[2]:  <https://github.com/ArrowElectronics/hdl/tree/R20.1_TE_DSD_1.0/library/spi_engine/axi_spi_engine/axi_spi_engine_hw.tcl>   
 
<br>  

## Configuration Parameters  

| Name | Description | Default |  
|:---|:----|:----|
| `ASYNC_SPI_CLK` | If set to *1* the `s_axi_aclk` and `spi_clk` clocks are assumed to be asynchronous. | 1 |
| `CMD_FIFO_ADDRESS_WIDTH` | Configures the size of the *command FIFO*. | 4 |
| `SDO_FIFO_ADDRESS_WIDTH` | Configures the size of the *serial-data out FIFO*. | 5 |
| `SDI_FIFO_ADDRESS_WIDTH` | Configures the size of the *serial-data in FIFO*. | 5 |
| `NUM_OFFLOAD` | The number of offload control interfaces | 0 |  
<br>  


## Signal and Interface Pins
| Name | Type | Description |
|:-----|:-----|:------------|
| `s_axi_aclk` | Clock | All `s_axi` signals and `irq` are synchronous to this clock. |
| `s_axi_aresetn` | Synchronous active-low reset | Resets the internal state of the peripheral. |
| `s_axi` | AXI-Lite bus slave | Memory-mapped AXI-lite bus that provides access to modules register map. |
| `irq` | Level-High Interrupt | Interrupt output of the module. Is asserted when at least one of the modules interrupt is pending and unmasked. |
| `spi_clk` | Clock | All `spi_engine_ctrl` signals and `spi_resetn` are synchronous to this clock. |
| `spi_engine_ctrl` | [SPI Engine Control Interface][3] slave  | *SPI Engine Control* stream that contains commands and data for the execution module. |
| `spi_resetn` | Output | This signal is asserted when the module is disabled through the _ENABLE_ register. Typically used as the reset for the _SPI Engine_ modules connected to these modules. |

[3]:  <https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7768‐1-Platform-FPGA-Architecture-SPI-Engine-Control-Interface>  

<br>  

## Register Map  
### SPI Engine (axi_spi_engine) 
<!-- 
{{page>:resources:fpga:docs:hdl:regmap##SPI Engine (axi_spi_engine)&nofooter&noeditbtn}}
--> 
<details>
<summary>
<i>click to expand register map</i>
</summary>
  
<br>
<i>click on table to use arrow keys for scrolling left or right</i>
 

<table>
<tr><th colspan="2">Address</th><th rowspan="2">Register</th><th rowspan="2">Bits</th><th rowspan="2">Name</th><th rowspan="2">Type</th><th rowspan="2">Default</th><th rowspan="2">Description</th></tr>
<tr><th>DWORD</th><th>BYTE</th></tr>
<tr><th rowspan="3">0x00</th><th rowspan="3">0x0000</th><th rowspan="3">VERSION</th><td>[31:16]</td><td>VERSION_MAJOR</td><td>RO</td><td>0x01</td><td rowspan="3">Version of the peripheral.  Follows semantic version.  Current version 1.00.71</td></tr>
<tr><td>[15:0]</td><td>VERSION_MINOR</td><td>RO</td><td>0x00</td></tr>
<tr><td>[7:0]</td><td>VERSION_PATCH</td><td>RO</td><td>0x71</td></tr>
<tr><th>0x01</th><th>0x0004</th><th>PERIPHERAL_ID</th><td>[31:0]</td><td>PERIPHERAL_ID</td><td>RO</td><td>ID</td><td>Value of the ID configuration parameter. In case of multiple instances, each instance will have a unique ID</td></tr>
<tr><th>0x02</th><th>0x0008</th><th>SCRATCH</th><td>[31:0]</td><td>SCRATCH</td><td>RW</td><td>0x00000000</td><td>Scratch register useful for debug</td></tr>
<tr><th>0x03</th><th>0x000c</th><th>DATA_WIDTH</th><td>[31:0]</td><td>DATA_WIDTH</td><td>RO</td><td>0x00000008</td><td>Data width fo the SDI/SDO parallel interface. It is equal to the max supported transfer length in bits</td></tr>
<tr><th>0x10</th><th>0x0040</th><th>ENABLE</th><td>[31:0]</td><td>ENABLE</td><td>RW</td><td>0x00000001</td><td>Enable register. If the enable bit is set to <i>1</i> the internal state of the peripheral is reset. <b>For proper operation, the bit needs to be set to <i>0</i></b>.</td></tr>
<tr><th rowspan="4">0x20</th><th rowspan="4">0x0080</th><th rowspan="4">IRQ_MASK</th><td>[0]</td><td>CMD_ALMOST_EMPTY</td><td>RW</td><td>0x0</td><td>If set to <i>0</i> the CMD_ALMOST_EMPTY interrupt is masked.</td></tr>
<tr><td>[1]</td><td>SDO_ALMOST_EMPTY</td><td>RW</td><td>0x0</td><td>If set to <i>0</i> the SDO_ALMOST_EMPTY interrupt is masked.</td></tr>
<tr><td>[2]</td><td>SDI_ALMOST_FULL</td><td>RW</td><td>0x0</td><td>If set to <i>0</i> the SDI_ALMOST_EMPTY interrupt is masked.</td></tr>
<tr><td>[3]</td><td>SYNC_EVENT</td><td>RW</td><td>0x0</td><td>If set to <i>0</i> the SYNC_EVENT interrupt is masked.</td></tr>
<tr><th>0x21</th><th>0x0084</th><th>IRQ_PENDING</th><td>[31:0]</td><td>IRQ_PENDING</td><td>RW1C</td><td>0x00000000</td><td>Pending IRQs with mask.</td></tr>
<tr><th>0x22</th><th>0x0088</th><th>IRQ_SOURCE</th><td>[31:0]</td><td>IRQ_SOURCE</td><td>RO</td><td>0x00000000</td><td>Pending IRQs without mask.</td></tr>
<tr><th>0x30</th><th>0x00c0</th><th>SYNC_ID</th><td>[31:0]</td><td>SYNC_ID</td><td>RO</td><td>0x00000000</td><td>Last synchronization event ID received from the SPI Engine control interface.</td></tr>
<tr><th>0x34</th><th>0x00d0</th><th>CMD_FIFO_ROOM</th><td>[31:0]</td><td>CMD_FIFO_ROOM</td><td>RO</td><td>0x????????</td><td>Number of free entries in the command FIFO. The reset value of the CMD_FIFO_ROOM register depends on the setting of the CMD_FIFO_ADDRESS_WIDTH parameter.</td></tr>
<tr><th>0x35</th><th>0x00d4</th><th>SDO_FIFO_ROOM </th><td>[31:0]</td><td>SDO_FIFO_ROOM</td><td>RO</td><td>0x????????</td><td>Number of free entries in the serial-data-out FIFO. The reset value of the SDO_FIFO_ROOM register depends on the setting of the SDO_FIFO_ADDRESS_WIDTH parameter.</td></tr>
<tr><th>0x36</th><th>0x00d8</th><th>SDO_FIFO_LEVEL </th><td>[31:0]</td><td>SDO_FIFO_LEVEL</td><td>RO</td><td>0x????????</td><td>Number of valid entries in the serial-data-out FIFO.</td></tr>
<tr><th>0x38</th><th>0x00e0</th><th>CMD_FIFO</th><td>[31:0]</td><td>CMD_FIFO</td><td>WO</td><td>0x????????</td><td>Command FIFO register. Writing to this register inserts an entry into the command FIFO. Writing to this register when the command FIFO is full has no effect and the written entry is discarded. Reading from this register always returns <i>0x00000000</i>.</td></tr>
<tr><th>0x39</th><th>0x00e4 </th><th>SDO_FIFO </th><td>[31:0]</td><td>SDO_FIFO</td><td>WO</td><td>0x????????</td><td>SDO FIFO register. Writing to this register inserts an entry into the SDO FIFO. Writing to this register when the SDO FIFO is full has no effect and the written entry is discarded. Reading from this register always returns <i>0x00000000</i>.</td></tr>
<tr><th>0x3a</th><th>0x00e8 </th><th>SDI_FIFO </th><td>[31:0]</td><td>SDI_FIFO</td><td>RO</td><td>0x????????</td><td>SDI FIFO register. Reading from this register removes the first entry from the SDI FIFO. Reading this register when the SDI FIFO is empty will return undefined data. Writing to it has no effect.</td></tr>
<tr><th>0x3c</th><th>0x00f0 </th><th>SDI_FIFO_PEEK </th><td>[31:0]</td><td>SDI_FIFO_PEEK</td><td>RO</td><td>0x????????</td><td>SDI FIFO peek register. Reading from this register returns the first entry from the SDI FIFO, but without removing it from the FIFO. Reading this register when the SDI FIFO is empty will return undefined data. Writing to it has no effect.</td></tr>
<tr><th>0x40</th><th>0x0100 </th><th>OFFLOAD0_EN </th><td>[31:0]</td><td>OFFLOAD0_EN </td><td>RW</td><td>0x00000000</td><td>Set this bit to enable the offload module.</td></tr>
<tr><th>0x41</th><th>0x0104 </th><th>OFFLOAD0_STATUS </th><td>[31:0]</td><td>OFFLOAD0_STATUS </td><td>RO</td><td>0x00000000</td><td>Offload status register.</td></tr>
<tr><th>0x42</th><th>0x0108 </th><th>OFFLOAD0_MEM_RESET </th><td>[31:0]</td><td>OFFLOAD0_MEM_RESET </td><td>WO</td><td>0x00000000</td><td>Resets the memory of the offload module.</td></tr>
<tr><th>0x44</th><th>0x0110 </th><th>OFFLOAD0_CDM_FIFO </th><td>[31:0]</td><td>OFFLOAD0_CDM_FIFO </td><td>WO</td><td>0x????????</td><td>Offload command FIFO register. Writing to this register inserts an entry into the command FIFO of the offload module. Writing to this register when the command FIFO is full has no effect and the written entry is discarded. Reading from this register always returns <i>0x00000000</i>.</td></tr>
<tr><th>0x45</th><th>0x0114 </th><th>OFFLOAD0_SDO_FIFO </th><td>[31:0]</td><td>OFFLOAD0_SDO_FIFO </td><td>WO</td><td>0x????????</td><td>Offload SDO FIFO register. Writing to this register inserts an entry into the offload SDO FIFO. Writing to this register when the SDO FIFO is full has no effect and the written entry is discarded. Reading from this register always returns <i>0x00000000</i>.</td></tr>
<tr><th>0x48</th><th>0x0120 </th><th>PULSE_GEN_PERIOD </th><td>[31:0]</td><td>PULSE_GEN_PERIOD  </td><td>RW</td><td>0x00000000</td><td>Output register for pulse generation period. Can be configured from software.</td></tr>
</table>

</details>  


| Access Type|Name|Description|
|:----|:----|:----|
| RO | Read-only  | Reads will return the current register value. Writes have no effect.|
| RW | Read-write | Reads will return the current register value. Writes will change the current register value.|
| WO | Write-only | Writes will change the current register value.  Reads have no effect.|
| RW1C | Write-1-to-clear | Reads will return the current register value. Writing the register will clear those bits of the register which were set to *1* in the value written. Bits are set by hardware.|

<br>  

## Theory of Operation  

Typically a software application running on a CPU will be able to execute much faster than the _SPI Engine_ command will be processed. In order to allow the software to execute other tasks while the _SPI Engine_ is busy processing commands, the _AXI SPI Engine_ peripheral offers interrupt-driven notification which can be used to notify the software when a SPI command has been executed. In order to reduce the necessary context switches, the _AXI SPI Engine_ peripheral incorporates FIFOs to buffer the command as well as the data streams.

### FIFOs  

The _AXI SPI Engine_ peripheral has three FIFOs, one for each of the _command_, _SDO_ and _SDI_ streams. The size of the FIFOs can be configured by setting the `CMD_FIFO_ADDRESS_WIDTH`, `SDO_FIFO_ADDRESS_WIDTH` and `SDI_FIFO_ADDRESS_WIDTH` parameters.

One end of the FIFOs are connected to a memory-mapped register and can be accessed via the AXI-Lite interface. The other end is directly connected to the matching stream of the [SPI Engine Control interface](https://github.com/ArrowElectronics/data-storm-daq/wiki/ADD7768‐1-Platform-FPGA-Architecture-SPI-Engine-Control-Interface)

Data can be inserted into the command FIFO by writing to the `CMD_FIFO` register and new data can be inserted into the `SDO_FIFO` register. If an application attempts to write to a FIFO while the FIFO is already full, the data is discarded and the state of the FIFO remains unmodified. The number of empty entries in the _command FIFO_ and _SDO FIFO_ can be queried by reading the `CMD_FIFO_ROOM` or `SDO_FIFO_ROOM` register.

Data can be removed from the _SDI FIFO_ by reading from the `SDI_FIFO` register. If an application attempts to read data while the FIFO is empty undefined data is returned and the state of the FIFO remains unmodified. It is possible to read the first entry in the SDI FIFO without removing it by reading from the `SDI_FIFO_PEEK` register. The number of valid entries in the SDI FIFO register can be queried by reading the `SDI_FIFO_LEVEL` register.

If the peripheral is disabled by setting the `ENABLE` register to _0_, any data stored in the FIFOs is discarded and the state of the FIFO is reset.  

#### Synchronization Events  

Synchronization events can be used to notify the software application about the progress of the command stream. An application can insert a `SYNC` instruction at any point in the command stream. If the execution module reaches the `SYNC` instruction it will generate an event on the _SYNC_ stream. When this event is received by the _AXI SPI Engine_ peripheral it will update the `SYNC_ID` register with the received event ID and will assert the `SYNC_EVENT` interrupt.

Typically the `SYNC` instruction should be inserted after the last instruction in a SPI transaction. This will allow the application to be notified about the completion of the transaction and allows it to do further processing based on the result of the transaction.

It is recommended that synchronization IDs are generated in a monotonic incrementing or decrementing manner. This makes it possible to easily check if an event has completed by checking if it is less or equal (incrementing IDs) or more or equal (decrementing IDs) to the ID of the last completed event.

#### Interrupts 

The _SPI Engine AXI_ peripheral has 4 internal interrupts: One for each of the FIFOs which are asserted when the FIFO level falls bellow the _almost empty_ level (for the command or SDO FIFO) or rises above the _almost full_ level (for the SDI FIFO); and one interrupt which is asserted when a new synchronization event arrives. The peripheral has 1 external interrupt which is supposed to be connected to the upstream interrupt controller. The external interrupt is a logical _OR_-operation over the internal interrupts, meaning if at least one of the internal interrupts is asserted the external interrupt is asserted, and only if all internal interrupts are de-asserted the external interrupt is de-asserted. In addition, each interrupt has a mask bit which can be used to stop the propagation of the internal interrupt to the external interrupt. If an interrupt is masked it will count towards the external interrupt state as if it were not asserted. The mask bits can be modified by writing to the `IRQ_MASK` register. The raw interrupt status can be read from the `IRQ_SOURCE` register and the combined state of the `IRQ_MASK` and raw interrupt state can be read from the `IRQ_PENDING` register.

<code>
IRQ_PENDING = IRQ_SOURCE & IRQ_MASK;
IRQ = |IRQ_PENDING;
</code>
<br><br>  

#### FIFO Threshold Interrupts  

The FIFO threshold interrupts can be used by software for flow control of the _command_, _SDI_ and _SDO_ streams. If an application wants to send more data than the FIFO can hold, the application can write samples into the FIFO until it is full, then suspend the operation and wait for the _almost empty_ interrupt, and then continue writing data to the FIFO. Similarly, when the application wants to read more data than the FIFO can hold, it should listen for the _almost full_ interrupt and read data from the FIFO when it occurs.

The FIFO threshold interrupt is asserted when then FIFO level rises above the watermark and is automatically de-asserted when the level drops below the watermark.

#### SYNC_EVENT Interrupt  

The `SYNC_EVENT` interrupt is asserted when a new sync event is received from the sync stream. An application that generated a `SYNC` instruction on the command stream can use this interrupt to be notified when the sync instruction has been completed. To de-assert, the `SYNC_EVENT` interrupt the reception of the interrupt needs to be acknowledged by the application by writing a _1_ to the `SYNC_EVENT` bit in the `IRQ_PENDING` register.


<br>

***
<br>

[**Return to AD7768-1 Platform FPGA Architecture**](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7768‐1-Platform-FPGA-Architecture)  
[**Return to Platform Architecture Table of Contents**](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7768‐1-Platform-Architecture)  

<br>

<table><tr><td border="0"><i>Information on this site was obtained from</i></td><td>
<a href="https://wiki.analog.com/"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/></a></td></tr></table>
