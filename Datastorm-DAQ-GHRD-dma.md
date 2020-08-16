# High-Speed DMA Controller Peripheral

The AXI DMAC is a high-speed, high-throughput, general purpose DMA controller intended to be used to transfer data between system memory and other peripherals like high-speed converters.

## Features

   * Supports multiple interface types
      * AXI3/4 memory mapped
      * AXI4 Streaming
      * ADI FIFO interface
   * Zero-latency transfer switch-over architecture
      * Allows **continuous** high-speed streaming
   * Cyclic transfers
   * 2D transfers

## Files

| Name | Description |
| --- | --- |
| axi_dmac.v | Verilog source for the peripheral. |

## Block Diagram

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/axi_dmac.png"  width="800" hspace="40">  


## Synthesis Configuration Parameters

| Name | Description | Default |
| --- | --- | --- |
| ID | Instance identification number. | 0 |
| DMA_DATA_WIDTH_SRC | Data path width of the source interface in bits. | 64 |
| DMA_DATA_WIDTH_DEST | Data path width of the destination interface in bits. | 64 |
| DMA_LENGTH_WIDTH | Width of transfer length control register in bits. Limits length of the transfers to 2\*\*__DMA_LENGTH_WIDTH__. | 24 |
| DMA_2D_TRANSFER | Enable support for 2D transfers. | 1 |
| ASYNC_CLK_REQ_SRC | Whether the request and source clock domains are asynchronous. | 1 |
| ASYNC_CLK_SRC_DEST | Whether the source and destination clock domains are asynchronous.  | 1 |
| ASYNC_CLK_DEST_REQ | Whether the destination request clock domains are asynchronous.  | 1 |
| AXI_SLICE_DEST | Whether to insert a extra register slice on the source data path. | 0 |
| AXI_SLICE_SRC | Whether to insert a extra register slice on the destination data path. | 0 |
| SYNC_TRANSFER_START | Enable the transfer start synchronization feature. | 0 |
| CYCLIC | Enable support for Cyclic transfers. | 1 |
| DMA_AXI_PROTOCOL_SRC | AXI protocol version of the source interface (0 = AXI4, 1 = AXI3). | 0 |
| DMA_AXI_PROTOCOL_DEST | AXI protocol version of the destionation interface (0 = AXI4, 1 = AXI3). | 0 |
| DMA_TYPE_SRC | Interface type for the source interface. (0 = AXI-MM, 1 = AXI-Streaming, 2 = ADI-FIFO). | 2 |
| DMA_TYPE_DEST | Interface type for the destination interface. (0 = AXI-MM, 1 = AXI-Streaming, 2 = ADI-FIFO). | 0 |
| DMA_AXI_ADDR_WIDTH | Maximum address width for AXI interfaces. | 32 |
| MAX_BYTES_PER_BURST | Maximum size of bursts in bytes. Must be power of 2 in a range of 2 beats to 4096 bytes. The size of the burst is limited by the largest burst that both source and destination supports. This depends on the selected protocol. For AXI3 the maximum beats per burst is 16, while for AXI4 is 256. For non AXI interfaces the maximum beats per burst is in theory unlimited but it is set to 1024 to provide a reasonable upper threshold. This limitation is done internally in the core. | 128 |
| FIFO_SIZE | Size of the store-and-forward memory in bursts. Size of a burst is defined by the __MAX_BYTES_PER_BURST__ parameter. Must be power of 2 in the range of 2 to 32.| 4 |
| DISABLE_DEBUG_REGISTERS | Disable debug registers. | 0 |
| ENABLE_DIAGNOSTICS_IF | Add insight into internal operation of the core, for debug purposes only. | 0 |

## Signal and Interface Pins

| Name | Type | Description |
| --- | --- | --- |
| ___s_axi_aclk___ | Clock | All ___s_axi___ signals and ___irq___ are synchronous to this clock. |
| ___s_axi_aresetn___ | Synchronous active low reset | Resets the internal state of the peripheral. |
| ___s_axi___ | AXI4-Lite bus slave | Memory mapped AXI-lite bus that provides access to modules register map. |
| ___irq___ | Level-High Interrupt | Interrupt output of the module. Is asserted when at least one of the modules interrupt is pending and enabled. |
| ___m_src_axi_aclk___ | Clock | The ___m_src_axi___ interface is synchronous to this clock. Only present when __DMA_TYPE_SRC__ parameter is set to AXI-MM (0). |
| ___m_src_axi_aresetn___ | Synchronous active low reset  | Reset for the ___m_src_axi___ interface. Only present when __DMA_TYPE_SRC__ parameter is set to AXI-MM (0). |
| ___m_src_axi___ | AXI3/AXI4 bus master | |
| ___m_dest_axi_aclk___ | Clock | The ___m_src_axi___ interface is synchronous to this clock. Only present when __DMA_TYPE_DEST__ parameter is set to AXI-MM (0). |
| ___m_dest_axi_aresetn___ | Synchronous active low reset  | Reset for the ___m_dest_axi interface. Only present when __DMA_TYPE_DEST__ parameter is set to AXI-MM (0). |
| ___m_dest_axi___ | AXI3/AXI4 bus master | |
| ___s_axis_aclk___ | Clock | The ___s_axis___ interface is synchronous to this clock. Only present when __DMA_TYPE_SRC__ parameter is set to AXI-Streaming (1). |
| ___s_axis___ | AXI-streaming bus slave | Only present when __DMA_TYPE_SRC parameter is set to AXI-Streaming (1). |
| ___m_axis_aclk___ | Clock | The ___m_axis___ interface is synchronous to this clock. Only present when __DMA_TYPE_DEST__ parameter is set to AXI-Streaming (1). |
| ___m_axis___ | AXI-streaming bus master | Only present when __DMA_TYPE_DEST__ parameter is set to AXI-Streaming (1). |
| ___fifo_wr_clk___ | Clock | The ___fifo_wr___ interface is synchronous to this clock. Only present when __DMA_TYPE_SRC__ parameter is set to FIFO (2). |
| ___fifo_wr___ | FIFO write interface | Only present when __DMA_TYPE_SRC__ parameter is set to FIFO (2). |
| ___fifo_rd_clk___ | Clock | The ___fifo_rd___ interface is synchronous to this clock. Only present when __DMA_TYPE_DEST__ parameter is set to FIFO (2). |
| ___fifo_rd___ | FIFO read interface | Only present when __DMA_TYPE_DEST__ parameter is set to FIFO (2). |
| ___dest_diag_level_bursts___ | Diagnostics interface | Only present when __ENABLE_DIAGNOSTICS_IF__ parameter is set . |

## Register Map


| DWORD| BYTE | Bits | Name | Type | Default | Description |
| --- | --- | --- | --- | --- | --- | --- |
| __0x000__ | __0x0000__ | __VERSION__ | | | | __Version of the peripheral. Follows semantic versioning. Current version 4.03.61.|
| | | [31:16] | VERSION_MAJOR | RO | 0x04 |	
| | | [15:8] | VERSION_MINOR | RO | 0x03 |
| | | [7:0] | VERSION_PATCH | RO | 0x61	|
| __0x001__ | __0x0004__ | __PERIPHERAL_ID__ |	
| | | [31:0] | PERIPHERAL_ID | RO | ID | Value of the ID configuration parameter.|
| __0x002__ | __0x0008__ | __SCRATCH__ |	
| | | [31:0] | SCRATCH | RW | 0x00000000 | Scratch register useful for debug.|
| __0x003__ | __0x000c__ | __IDENTIFICATION__ |	
| | | [31:0] | IDENTIFICATION | RO | 0x444D4143 | Peripheral identification ('D', 'M', 'A', 'C').|
| __0x003__ | __0x000c__ | __INTERFACE_DESCRIPTION__|	
| | | [3:0] | DATA_WIDTH_SRC_LOG2 | R | log2(DMA_DATA_WIDTH_DEST) | Width of data bus on destination interface. Log2 of interface data widths in bits.|
| | | [4:5] | DMA_TYPE_DEST | R | DMA_TYPE_DEST | Value of DMA_TYPE_DEST parameter.(0 - Axi MemoryMap, 1 - AXI Stream, 2 - FIFO|
| | | [11:8] | DATA_WIDTH_SRC_LOG2 | R | log2(DMA_DATA_WIDTH_SRC) | Width of data bus on source interface. Log2 of interface data widths in bits.|
| | | [13:12] | DMA_TYPE_SRC | R | DMA_TYPE_SRC | Value of DMA_TYPE_SRC parameter.(0 - Axi MemoryMap, 1 - AXI Stream, 2 - FIFO|
| __0x020__ | __0x0080__ | __IRQ_MASK__|
| | | [1] | TRANSFER_COMPLETED | RW | 0x1 | Masks the TRANSFER_COMPLETED IRQ.|
| | | [0] | TRANSFER_QUEUED | RW | 0x1 | Masks the TRANSFER_QUEUED IRQ.|
| __0x021__ | __0x0084__ | __IRQ_PENDING__|
| | | [1] | TRANSFER_COMPLETED | RW1C | 0x0 | This bit will be asserted if a transfer has been completed and the TRANSFER_COMPLETED bit in the IRQ_MASK register is not set. Either if all bytes have been transferred or an error occurred during the transfer.|
| | | [0] | TRANSFER_QUEUED | RW1C | 0x0 | This bit will be asserted if a transfer has been queued and it is possible to queue the next transfer. It can be masked out by setting the TRANSFER_QUEUED bit in the IRQ_MASK register.|
| __0x022__ | __0x0088__ | __IRQ_SOURCE__|
| | | [1] | TRANSFER_COMPLETED | RO | 0x0 | This bit will be asserted if a transfer has been completed. Either if all bytes have been transferred or an error occurred during the transfer. Cleared together with the corresponding IRQ_PENDING bit.|
| | | [0] | TRANSFER_QUEUED | RO | 0x0 | This bit will be asserted if a transfer has been queued and it is possible to queue the next transfer. Cleared together with the corresponding IRQ_PENDING bit.|
| __0x100__ | __0x0400__ | __CONTROL__|
| | | [1] | PAUSE | RW | 0x0 | When set to 1 the currently active transfer is paused. It will be resumed once the bit is cleared again.|
| | | [0] | ENABLE | RW | 0x0 | When set to 1 the DMA channel is enabled.|
| __0x101__ | __0x0404__ | __TRANSFER_ID__|
| | | [4:0] | TRANSFER_ID | RO | 0x00 | This register contains the ID of the next transfer. The ID is generated by the DMAC and after the transfer has been started can be used to check if the transfer has finished by checking the corresponding bit in the TRANSFER_DONE register. The contents of this register is only valid if TRANSFER_SUBMIT is 0.|
| __0x102__ | __0x0408__ | __TRANSFER_SUBMIT__|
| | | [0] | TRANSFER_SUBMIT | RW | 0x00 | Writing a 1 to this register queues a new transfer. The bit transitions back to 0 once the transfer has been queued or the DMA channel is disabled. Writing a 0 to this register has no effect.|
| __0x103__ | __0x040c__ | __FLAGS__|
| | | [0] | CYCLIC | RW | CYCLIC | Setting this field to 1 puts the DMA transfer into cyclic mode. In cyclic mode the controller will re-start a transfer again once it has finished. In cyclic mode no end-of-transfer interrupts will be generated.|
| | | [1] | TLAST | RW | 0x1 | When setting this bit for a MM to AXIS transfer the TLAST signal will be asserted during the last beat of the transfer. For AXIS to MM transfers the TLAST signal from the AXIS interface is monitored. After its occurrence all descriptors are ignored until this bit is set.|
| | | [2] | PARTIAL_REPORTING_EN | RW | 0x0 | When setting this bit the length of partial transfers caused eventually by TLAST will be recorded.|
| __0x104__ | __0x0410__ | __DEST_ADDRESS__|
| | | [31:0] | DEST_ADDRESS | RW | 0x00000000 | This register contains the destination address of the transfer. The address needs to be aligned to the bus width. This register is only valid if the DMA channel has been configured for write to memory support.|
| __0x105__ | __0x0414__ | __SRC_ADDRESS__|
| | | [31:0] | SRC_ADDRESS | RW | 0x00000000 | This register contains the source address of the transfer. The address needs to be aligned to the bus width. This register is only valid if the DMA channel has been configured for read from memory support.|
| __0x106__ | __0x0418__ | __X_LENGTH__|
| | | [23:0] | X_LENGTH | RW | {log2(max(DMA_DATA_WIDTH_SRC, DMA_DATA_WIDTH_DEST)/8) {1'b1}} | Number of bytes to transfer - 1.|
| __0x107__ | __0x041c__ | __Y_LENGTH__|
| | | [23:0] | Y_LENGTH | RW | 0x000000 | Number of rows to transfer - 1. Note, this field is only valid if the DMA channel has been configured with 2D transfer support.|
| __0x108__ | __0x0420__ | __DEST_STRIDE__|
| | | [23:0] | DEST_STRIDE | RW | 0x000000 | The number of bytes between the start of one row and the next row for the destination address. Needs to be aligned to the bus width. Note, this field is only valid if the DMA channel has been configured with 2D transfer support and write to memory support.|
| __0x109__ | __0x0424__ | __SRC_STRIDE__|
| | | [23:0] | SRC_STRIDE | RW | 0x000000 | The number of bytes between the start of one row and the next row for the source address. Needs to be aligned to the bus width. Note, this field is only valid if the DMA channel has been configured with 2D transfer and read from memory support.|
| __0x10a__ | __0x0428__ | __TRANSFER_DONE__ |||| If bit x is set in this register the transfer with ID x has been completed. The bit will automatically be cleared when a new transfer with this ID is queued and will be set when the transfer has been completed.|
| | | [0] | TRANSFER_0_DONE | RO | 0x0 | If this bit is set the transfer with ID 0 has been completed.|
| | | [1] | TRANSFER_1_DONE | RO | 0x0 | If this bit is set the transfer with ID 1 has been completed.|
| | | [2] | TRANSFER_2_DONE | RO | 0x0 | If this bit is set the transfer with ID 2 has been completed.|
| | | [3] | TRANSFER_3_DONE | RO | 0x0 | If this bit is set the transfer with ID 3 has been completed.|
| | | [31] | PARTIAL_TRANSFER_DONE | RO | 0x0 | If this bit is set at least one partial transfer was transferred. This field will reset when the ENABLE control bit is reset or when all information on partial transfers was read through PARTIAL_TRANSFER_LENGTH and PARTIAL_TRANSFER_ID registers.|
| __0x10b__ | __0x042c__ | __ACTIVE_TRANSFER_ID__|
| | | [4:0] | ACTIVE_TRANSFER_ID | RO | 0x00 | ID of the currently active transfer. When no transfer is active this register will be equal to the TRANSFER_ID register.|
| __0x10c__ | __0x0430__ | __STATUS__|
| | | [31:0] | RESERVED | RO | 0x00 | This register is reserved for future usage. Reading it will always return 0.|
| __0x10d__ | __0x0434__ | __CURRENT_DEST_ADDRESS__|
| | | [31:0] | CURRENT_DEST_ADDRESS | RO | 0x00 | Address to which the next data sample is written to. This register is only valid if the DMA channel has been configured for write to memory support.|
| __0x10e__ | __0x0438__ | __CURRENT_SRC_ADDRESS__|
| | | [31:0] | CURRENT_SRC_ADDRESS | RO | 0x00 | Address form which the next data sample is read. This register is only valid if the DMA channel has been configured for read from memory support.|
| __0x112__ | __0x0448__ | __TRANSFER_PROGRESS__|
| | | [23:0] | TRANSFER_PROGRESS | RO | 0x000000 | This field presents the number of bytes transferred to the destination for the current transfer. This register will be cleared once the transfer completes. This should be used for debugging purposes only.|
| __0x113__ | __0x044c__ | __PARTIAL_TRANSFER_LENGTH__|
| | | [31:0] | PARTIAL_LENGTH | RO | 0x000000 | Length of the partial transfer in bytes. Represents the number of bytes received until the moment of TLAST assertion. This will be smaller than the programmed length from the X_LENGTH and Y_LENGTH registers.|
| __0x114__ | __0x0450__ | __PARTIAL_TRANSFER_ID__ |||| __Must be read after the PARTIAL_TRANSFER_LENGTH registers.__ |
| | | [1:0] | PARTIAL_TRANSFER_ID | RO | 0x0 | ID of the transfer that was partial.|

| Access Type | Name | Description |
| --- | --- | --- |
| RO | Read-only | Reads will return the current register value. Writes have no effect. |
| RW | Read-write | Reads will return the current register value. Writes will change the current register value. |
| RW1C | Write-1-to-clear | Reads will return the current register value. Writing the register will clear those bits of the register which were set to 1 in the value written. Bits are set by hardware. |
| RW1S | Write-1-to-set | Reads will return the current register value. Writing the register will set those bits of the register which were set to 1 in the value written. Bits are cleared by hardware. |
| V | Volatile | The V suffix indicates that the register is volatile and its content might change without software interaction. The value of registers without the volatile designation will change without an explicit write done by software. |

## Theory of Operation

### HDL Synthesis Settings
#### Sizing of the internal store-and-forward data buffer

An internal buffer is used to store data from the source interface before it is forwarded to the destination once that can accept it.
The purpose of the buffer is to even out the rate mismatches between the source and destination. e.g if the destination is a FIFO interface with a fixed 
data rate and the source is a MM interface, the intent is to keep the buffer as full as possible so in case of the MM interface is not ready data can be still provided to the destination without risking an underflow. Similarly in case the destination is a MM interface and the source a FIFO interface with a fixed data rate, the intent is to keep the buffer as empty as possible so in case the MM interface is not ready data can be still accepted from the source without risking an overflow.

The size of the buffer in bytes is determined by the synthesis parameters of the module and it is equal to __FIFO_SIZE \* MAX_BYTES_PER_BURST__


The width of the buffer is sized to be the largest width from the source and destination interfaces.  
  * BUFFER_WIDTH_IN_BYTES = MAX(__DMA_DATA_WIDTH_SRC__,__DMA_DATA_WIDTH_DEST__)/8
  * BUFFER_DEPTH = __FIFO_SIZE \* MAX_BYTES_PER_BURST / BUFFER_WIDTH_IN_BYTES__


## Interfaces and Signals

### Register Map Configuration Interface

The register map configuration interface can be accessed through the [[AXI4-Lite]] __S_AXI__ interface. The interface is synchronous to the ___s_axi_aclk___. The ___s_axi_aresetn___ signal is used to reset the peripheral and should be asserted during system startup until the ___s_axi_aclk___ is active and stable. De-assertion of the reset signal should by synchronous to ___s_axi_aclk___.

## Data Interfaces

### AXI-Streaming slave
The interface back-pressures through the ___s_axis_ready___ signal. If the core is in the idle state the s_axis_ready signal will stay low until a descriptor is submitted. The ___s_axis_ready___ will go low once the internal buffer of the core is full. It will go high only after enough space is available to store at least a burst (__MAX_BYTES_PER_BURST__ bytes); Once the current transfer is finished and a new descriptor was not submitted the s_axis_ready will go low. The ___s_axis_ready___ will go low also when the __TLAST__ is used that asserts unexpectedly. Unexpectedly means that the transfer length defined by __TLAST__ is shorter than the transfer length programmed in the descriptor (__X_LENGHT__ register). If the next descriptor was already submitted the ___s_axis_ready___ will assert within few cycles, in other hand will stay low until a new descriptor is submitted. 

## Configuration Interface

The peripheral features a register map configuration interface that can be accessed through the AXI4-Lite __S_AXI__ port. The register map can be used to configure the peripherals operational parameters, query the current status of the device and query the features supported by the device.

### Peripheral Identification

The peripheral contains multiple registers that allow the identification of the peripheral as well as discovery of features that were configured at HDL synthesis time. Apart from the ''SCRATCH'' register all registers in this section are read only and writes to them will be ignored.

The __VERSION__ (__0x000__) register contains the version of the peripheral. The version determines the register map layout and general features supported by the peripheral. The version number follows [semantic versioning](http://semver.org). Increments in the major number indicate backwards incompatible changes, increments in the minor number indicate backwards compatible changes, patch letter increments indicate fixed incorrect behavior.

The __PERIPHERAL_ID__ (__0x004__) register contains the value of the __ID__ HDL configuration parameter that was set during synthesis. Its primary function is to allow to distinguish between multiple instances of the peripheral in the same design. 

The __SCRATCH__ (__0x008__) register is a general purpose 32-bit register that can be set to an arbitrary values. Reading the register will yield the value previously written (The value will be cleared when the peripheral is reset). It's content does not affect the operation of the peripheral. It can be used by software to test whether the register map is accessible or store custom peripheral associated data.

The ''IDENTIFICATION'' (''0x00c'') register contains the value of __"DMAC"__. This value is unique to this type of peripheral and can be used to ensure that the peripheral exists at the expected location in the memory mapped IO register space.

### Interrupt Handling

Interrupt processing is handled by three closely related registers. All three registers follow the same layout, each bit in the register corresponds to one particular interrupt.

When an interrupt event occurs it is recorded in the __IRQ_SOURCE__ (__0x088__) register. For a recorded interrupt event the corresponding bit is set to 1. If an interrupt event occurs while the bit is already set to 1 it will stay set to 1.

The __IRQ_MASK__ (__0x080__) register controls how recorded interrupt events propagate. An interrupt is considered to be enabled if the corresponding bit in the ''IRQ_MASK'' register is set to 0, it is considered to be disabled if the bit is set to 1.

Disabling an interrupt will not prevent it from being recorded, but only its propagation. This means if an interrupt event was previously recorded while the interrupt was disabled and the interrupt is being enabled the interrupt event will then propagate.

An interrupt event that has been recorded and is enabled propagates to the __IRQ_PENDING__ (__0x084__) register. The corresponding bit for such an interrupt will read as 1. Disabled or interrupts for which no events have been recorded will read as 0. Also if at least one interrupt has been recorded and is enabled the external ___irq___ signal will be asserted to signal the IRQ event to the upstream IRQ controller.

A recorded interrupt event can be cleared (or acknowledged) by writing a 1 to the corresponding bit to either the __IRQ_SOURCE__ or __IRQ_PENDING__ register. It is possible to clear multiple interrupt events at the same time by setting multiple bits in a single write operation.

For more details regarding interrupt operation see the [interrupts section](#interrupts) of this document.

### Transfer Configuration

The __DEST_ADDRESS__ (__0x410__) register contains the destination address of the transfer. The address must be aligned to the destination bus width, non-aligned addresses will be automatically aligned internally by setting the LSBs to 0. This register is only valid if the DMA channel has been configured for write to memory support.

The __SRC_ADDRESS__ (__0x414__) register contains the source address of the transfer. The address must be aligned to the source bus width, non-aligned addresses will be automatically aligned internally by setting the LSBs to 0. This register is only valid if the DMA channel has been configured for write to memory support.

The __X_LENGTH__ (__0x418__) register contains the number of bytes to transfer per row. The number of bytes is equal to the value of the register + 1 (E.g. a value of 0x3ff means 0x400 bytes).

The __Y_LENGTH__ (__0x418__) register contains the number of rows to transfer. The number of rows is equal to the value of the register + 1 (E.g. a value of 1079 means 1080 rows). This register is only valid if the DMA channel has been configured with 2D transfer support. If 2D transfer support is disabled the number of rows is always 1 per transfer.

The __SRC_STRIDE__ (__0x420__) and __DEST_STRIDE__ (__0x424__) registers contain the number of bytes between the start of one row and the next row. Needs to be aligned to the bus width. This field is only valid if the DMA channel has been configured with 2D transfer support.

The total number of bytes transferred is equal to (__X_LENGTH__ + __1__) \* (__Y_LENGTH__ + __1__).

The __FLAGS__ (__0x40C__) register controls the behavior of the transfer.
  * If the __CYCLIC__ (__[0]__) bit is set the transfer will run in [cyclic mode](#cyclic-transfers).
  * If the __TLAST__ (__[1]__) bit is set the ___TLAST___ signal will be asserted during the last beat of the AXI Stream transfer.

### Transfer Submission

Writing a 1 to the __TRANSFER_SUBMIT__ (__0x408__) register queues a new transfer. If the internal transfer queue is full the __TRANSFER_SUBMIT__ bit will stay asserted until room becomes available, the bit transitions back to 0 once the transfer has been queued. Writing a 0 to this register has no effect. Writing a 1 to the register while it is already 1 will also have no effect. When submitting a new transfer software should always check that the __TRANSFER_SUBMIT__ [0] bit is 0 before setting it, otherwise the transfer will not be queued.

If the DMA channel is disabled (__ENABLE__ control bit is set to 0) while a queuing operation is in progress it will be aborted and the __TRANSFER_SUBMIT__ bit will de-assert.

The __TRANSFER_ID__ (__0x404__) register contains the ID of the next transfer. The ID is generated by the DMA controller and can be used to check if a transfer has been completed by checking the corresponding bit in the __TRANSFER_DONE__ (__0x428__) register. The contents of this register is only valid if __TRANSFER_SUBMIT__ is 0. Software should read this register before asserting the __TRANSFER_SUBMIT__ bit.

### Transfer Status

The __TRANSFER_DONE__ (__0x428__) register indicates whether a submitted transfer has been completed. Each bit in the register corresponds to transfer ID. When a new transfer is submitted the corresponding bit in the register is cleared, once the the transfer has been completed the corresponding bit will be set.

The __ACTIVE_TRANSFER_ID__ (__0x42C__) register holds the ID of the currently active transfer. When no transfer is active the value of register will be equal to the value of the __TRANSFER_ID__ (__0x404__) register.

### Transfer length reporting

When using MM or FIFO source interfaces the amount of data which the core will transfer is defined by __X_LENGTH__ and __Y_LENGTH__ registers in the moment of the transfer submission. Once the corresponding bit from the __TRANSFER_DONE__ is set the programmed amount of data is transferred. 

When using streaming interface (AXIS) as source, the length of transfers will be defined by the assertion of ___TLAST___ signal which is unknown at the moment of transfer submission. In this case __X_LENGTH__ and __Y_LENGTH__ specified during the transfer submission will act as upper limits for the transfer.
Transfers where the TLAST occurs ahead of programmed length will be noted as partial transfers. 
If __PARTIAL_REPORTING_EN__ bit from the __FLAGS__ register is set, the length of partial transfers will be recorded and exposed through the __PARTIAL_TRANSFER_LENGTH__ and __PARTIAL_TRANSFER_ID__ registers. The availability of information regarding partial transfers is done through the __PARTIAL_TRANSFER_DONE__ field of __TRANSFER_DONE__ register.


During operation the __TRANSFER_PROGRESS__ register can be consulted to check the progress of the current transfer. The register presents the number of bytes the destination accepted during the in progress transfer.
This register will be cleared once the transfer completes. This register should be used for debugging purposes only.

### Transfer Tear-down

Non-cyclic transfers stop once the programmed amount of data is transferred to the destination.
Cyclic transfers needs to be stopped with software intervention by setting the __ENABLE__ control bit to 0.
In case if required, non cyclic transfers can be interrupted in the same way.  
The transfer tear down is done gracefully and is done at a burst resolution on MM interfaces and beat resolution on non-MM interfaces. DMAC shuts down gracefully as fast as possible while completing all in-progress MM transactions.

Source side:
For MM interface once the __ENABLE__ bit de-asserts the DMAC won't issue new requests towards the source interface but will wait until all pending requests are fulfilled by the source. 
For non-MM interfaces, once the __ENABLE__ bit de-asserts the DMAC will stop to accept new data. This will lead to partial bursts in the internal buffer but this data will be cleared/lost once the destination side completes all pending bursts. 

Destination side:
For MM interface the DMAC will complete all pending requests that have been started by issuing the address. 
For non-MM interfaces once the __ENABLE__ bit de-asserts the DMAC will stop to drive new data. All the data from the internal buffer will be cleared/lost. 
In case of AXIS the DMAC will wait for data to be accepted if valid is high since it can't just de-assert valid without breaking the interface semantics 


## Interrupts

The DMA controller supports interrupts to allow asynchronous notification of certain events to the CPU. This can be used as an alternative to busy-polling the status registers. Two types of interrupt events are implemented by the DMA controller.

The __TRANSFER_QUEUED__ interrupt is asserted when a transfer is moved from the register map to the internal transfer queue. This is equivalent to the __TRANSFER_SUBMIT__ register transitioning from 1 to 0. Software can use this interrupt as an indication that the next transfer can be submitted.

Note that a transfer being queued does not mean that it has been started yet. If other transfers are already queued those will be processed first.

The __TRANSFER_COMPLETED__ interrupt is asserted when a previously submitted transfer has been completed. To find out which transfer has been completed the __TRANSFER_DONE__ register should be checked.

Note that depending on the transfer size and interrupt latency it is possible for multiple transfers to complete before the interrupt handler runs. In that case the interrupt handler will only run once. Software should always check all submitted transfers for completion.

## 2D Transfers

If the __DMA_2D_TRANSFER__ HDL synthesis configuration parameter is set the DMA controller has support for 2D transfers.

A 2D transfer is composed of a number of rows with each row containing a certain number of bytes. Between each row there might be a certain amount of padding bytes that are skipped by the DMA.

For 2D transfers the __X_LENGTH__ register configures the number of bytes per row and the __Y_LENGTH__ register configures the number of rows. The __SRC_STRIDE__ and __DEST_STRIDE__ registers configure the number of bytes in between start of two rows.

E.g. the first row will start at the configured source or destination address, the second row will start at the configured source or destination address plus the stride and so on.

ROW_SRC_ADDRESS = SRC_ADDRESS + SRC_STRIDE \* N \
ROW_DEST_ADDRESS = DEST_ADDRESS + DEST_STRIDE \* N 

If support for 2D transfers is disabled only the X_LENGTH register is considered and the number of rows per transfer is fixed to 1.


## Cyclic Transfers

If the __CYCLIC__ HDL synthesis configuration parameter is set the DMA controller has support for cyclic transfers.

A cyclic transfer once completed will restart automatically with the same configuration. The behavior of cyclic transfer is equivalent to submitting the same transfer over and over again, but generates less software management overhead.

A transfer is cyclic if the __CYCLIC__ (__[0]__) bit of the __FLAGS__ (__0x40C__) is set to 1 during transfer submission.

For cyclic transfers no end-of-transfer interrupts will be generated. To stop a cyclic transfer the DMA channel must be disabled.

Any additional transfers that are submitted after the submission of a cyclic transfer (and before stopping the cyclic transfer) will never be executed.

## Transfer Start Synchronization

If the transfer start synchronization feature of the DMA controller is enabled the start of a transfer is synchronized to a flag in the data stream. This is primarily useful if the data stream does not have any back-pressure and one unit of data spans multiple beats (e.g. packetized data). This ensures that the data is properly aligned to the beginning of the memory buffer.

Data that is received before the synchronization flag is asserted will be ignored by the DMA controller.

For the FIFO write interface the ___fifo_wr_sync___ signal is the synchronization flag signal. For the AXI-Streaming interface the synchronization flag is carried in ''s_axis_user[0]''. In both cases the synchronization flag is qualified by the same control signal as the data.


## Diagnostics interface

For debug purposes a diagnostics interface is added to the core.\
The ___dest_diag_level_bursts___ signal adds insight into the fullness of the internal memory buffer during operation.\
The information is exposed in number of bursts where the size of a burst is defined by the __MAX_BYTES_PER_BURST__ parameter. The value of ___dest_diag_level_bursts___ increments for each burst accumulated in the DMACs internal buffer. It decrements once the burst leaves the DMAC on its destination port.
The signal is synchronous to the destination clock domain (___m_dest_axi_aclk___ or ___m_axis_aclk___ depending on __DMA_TYPE_DEST__).


## Limitations

### AXI 4kByte Address Boundary

Software must program the __SRC_ADDRESS__ and __DEST_ADDRESS__ registers in such way that AXI burst won't cross the 4kB address boundary. The following condition must hold: 

  * __MAX_BYTES_PER_BURST__ ≤ 4096; \\
  * __MAX_BYTES_PER_BURST__ is power of 2; \\
  * __​SRC/​DEST_ADDRESS__ ​mod __​MAX_BYTES_PER_BURST__ ​== 0 \\
  * __SRC/DEST_ADDRESS[11:0]__ + MIN(__X_LENGTH__+1,__MAX_BYTES_PER_BURST__) ≤ 4096 


### Address Alignment

Software must program the __SRC_ADDRESS__ and __DEST_ADDRESS__ registers to be multiple of the corresponding MM data bus. The following conditions must hold: 

  * __SRC_ADDRESS__ MOD (__DMA_DATA_WIDTH_SRC__/8) == 0
  * __DEST_ADDRESS__ MOD (__DMA_DATA_WIDTH_DEST__/8) == 0

### Transfer Length Alignment

Software must program the __X_LENGTH__ register to be multiple of the widest data bus. The following condition must hold: 

  * (__X_LENGTH__+1) MOD MAX(__DMA_DATA_WIDTH_SRC__, __DMA_DATA_WIDTH_DEST__)/8 == 0


## Software Support 

Analog Devices recommends to use the provided software drivers.
  * [[resources:tools-software:linux-drivers:axi-dmac|Analog Device AXI-DMAC DMA Controller Linux Driver]]

## Technical Support

Analog Devices will provide limited online support for anyone using the core with Analog Devices components (ADC, DAC, Video, Audio, etc) via the [EngineerZone](https://ez.analog.com/community/fpga).

__[Return to add display IP page](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-add-display)__\
__[Return to hdmi page](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-hdmi)__
