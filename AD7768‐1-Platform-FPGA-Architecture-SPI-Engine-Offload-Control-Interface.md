# SPI-Engine Offload Control Interface  

The _SPI-Engine Offload_ control interface is used to configure and control a [SPI-Engine offload core](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7768‐1-Platform-FPGA-Architecture-SPI-Engine-Offload-Module). It is used to activate/deactivate the core, as well re-program the _command_ and _SDO_ data RAM.

<a href="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/spi_engine_offload_dtl.png" >
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/spi_engine_offload_dtl.png" hspace="100" width="600" >
</a>  


## Files

| Name | Description |
|:---|:----|
| [spi_engine_offload_ctrl.xml][1] | Interface definition file |

[1]: https://github.com/ArrowElectronics/hdl/tree/R20.1_TE_DSD_1.0/library/spi_engine/spi_engine_offload/spi_engine_offload_ctrl.xml>


## Signal Pins  

| Name | Direction (Master) | Description |
|:---|:----|:----|
| `cmd_wr_en` | Output | If asserted `cmd_wr_data` is written to the command memory. |
| `cmd_wr_data` | Output | Data to write to the command memory. |
| `sdo_wr_en` | Output | If asserted `sdo_wr_data` is written to the SDO data memory. |
| `sdo_wr_data` | Output | Data to write to the SDO data memory. |
| `mem_reset` | Output | Reset the contents of both the command and SDO data memory. |
| `enable` | Output | If asserted the connected offload core will get enabled. |
| `enabled` | Input | If asserted the connected offload core is enabled. |

## Theory of Operation 

The _SPI-Engine Offload_ core typically implements two RAMs: one for the _command_ stream, and one for the _SDO data_ stream. If the `mem_reset` signal is asserted the content of both memories is cleared. Asserting `cmd_wr_en` will write the value of `cmd_wr_data` to the command memory and increase the write address by one. The next time `cmd_wr_en` is asserted, the next entry in the memory will be written, and so on. If `cmd_wr_en` is asserted more times then the size of the command memory (without a reset in between) undefined behavior will occur. `sdo_wr_en` and `sdo_wr_data` behave analogously for the SDO data memory.

If the `enable` signal the is asserted the _SPI-Engine Offload_ core will be active. This means it will listen to external trigger events and execute the stored SPI transfer when the external trigger is asserted. If `enable` is not asserted the core will no longer listen to trigger events, and it will not start new transfers. But it might still be busy executing a SPI transfer that was started previously. The `enabled` signal is used to indicate this and it will stay asserted even after `enable` as been deasserted until the currently active SPI transfer has been completed.

If either `enable` or `enabled` is asserted `cmd_wr_en`, `sdo_wr_en`, or `mem_reset` must not be asserted, otherwise undefined behavior can occur. In other words, as long as the _SPI-Engine Offload_ core is active, the content of both the _command_ and _SDO data_ memory must remain stable and be consistent.

<br><br>
***
[**Back to AD7768‐1 Platform FPGA Architecture**](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7768‐1-Platform-FPGA-Architecture)  

[**Return to Platform Architecture Table of Contents**](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7768‐1-Platform-Architecture)

