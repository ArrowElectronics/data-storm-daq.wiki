# ADRV9002 Platform FPGA Architecture

The kit is configured to allow the user to receive data in the Cyclone&reg; V SoC from the AD40xx's ADC using a serial SPI interface over the FMC LPC connector.
 

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/adrv9002/adrv9002_fpga_bd.png" width="900" />

## ADRV9001/ADRV9002 HDL Reference Design

This design allows controlling, receiving, and transmitting sample streams from/to an ADRV9001/ADRV9002 device through two independent source synchronous interfaces. Supports both CMOS and LVDS interface, but not at the same time. The selection of the I/O standard must be done with a parameter during build.

The design supports SDR or DDR modes in CMOS mode with one of four lanes, as in LVDS mode one or two lane mode. This is runtime selectable. 

### DAC Interface
   - Has DDS
   - Has PRBS Generation

### ADC Interface
   - Has PN checking
   - Has Data Formatter
   - Has programmable input delay

### Software Register Map

| Address | IP |
| --- | --- |
| 0x44A00000 | axi_adrv9001 Interface Core |
| 0x44A30000 | axi_dmac/axi_adrv9001_rx1_dma |
| 0x44A40000 | axi_dmac/axi_adrv9001_rx2_dma |
| 0x44A50000 | axi_dmac/axi_adrv9001_tx1_dma |
| 0x44A60000 | axi_dmac/axi_adrv9001_tx2_dma |

## AXI_ADRV9001/AXI_ADRV9002 Interface Core

### Interface Core Register Map

The register map of the core contains instances of several generic register maps like ADC common, ADC channel, DAC common, DAC channel etc. The following table presents the base addresses of each instance, after that can be found the detailed description of each generic register map. The absolute address of a register should be calculated by adding the instance base address to the registers relative address.

|Address ||Name |Description |
| --- | --- | --- | --- |
|DWORD |BYTE | | |
|0x0000 |0x0000 |RX1 BASE |See the [[#base_common_to_all_cores|Base (common to all cores)]] table for more detail |
|0x0000 |0x0000 |RX1 COMMON | See the [[#adc_common_axi_ad|ADC Common]] table for more detail |
|0x0000 |0x0000 |RX1 CHANNELS | See the [[#adc_channel_axi_ad|ADC Channel]] table for more detail |
|0x0200 |0x0800 |RX1 Delay control | See the [[#io_delay_control_axi_ad|IO Delay Control]] table for more detail |
|0x0400 |0x1000 |RX2 BASE |See the [[#base_common_to_all_cores|Base (common to all cores)]] table for more detail |
|0x0400 |0x1000 |RX2 COMMON | See the [[#adc_common_axi_ad|ADC Common]] table for more detail |
|0x0400 |0x1000 |RX2 CHANNELS | See the [[#adc_channel_axi_ad|ADC Channel]] table for more detail |
|0x0600 |0x1800 |RX2 Delay control | See the [[#io_delay_control_axi_ad|IO Delay Control]] table for more detail |
|0x0800 |0x2000 |TX1 BASE |See the [[#base_common_to_all_cores|Base (common to all cores)]] table for more detail |
|0x0800 |0x2000 |TX1 COMMON | See the [[#dac_common_axi_ad|DAC Common]] table for more detail |
|0x0800 |0x2000 |TX1 CHANNELS | See the [[#dac_channel_axi_ad|DAC Channel]] table for more detail |
|0x1000 |0x4000 |TX2 BASE |See the [[#base_common_to_all_cores|Base (common to all cores)]] table for more detail |
|0x1000 |0x4000 |TX2 COMMON | See the [[#dac_common_axi_ad|DAC Common]] table for more detail |
|0x1000 |0x4000 |TX2 CHANNELS | See the [[#dac_channel_axi_ad|DAC Channel]] table for more detail |
|0x1200 |0x4800 |TDD1 | See the [[#transceiver_tdd_control_axi_ad|Transceiver TDD Control]] table for more detail |
|0x1300 |0x4C00 |TDD2 | See the [[#transceiver_tdd_control_axi_ad|Transceiver TDD Control]] table for more detail |


### Base (common to all cores)

|Address|Bits|Name|Type|Default|Description|
| --- | --- | --- | --- |---|---|
|DWORD|BYTE|||||
|0x0000|0x0000|REG_VERSION|||Version and Scratch Registers|
|[31:0]|VERSION[31:0]|RO|0x00000000||Version number. Unique to all cores.|
|0x0001|0x0004|REG_ID|||Version and Scratch Registers|
||[31:0]|ID[31:0]|RO|0x00000000|Instance identifier number.|
|0x0002|0x0008|REG_SCRATCH|||Version and Scratch Registers|
||[31:0]|SCRATCH[31:0]|RW|0x00000000|Scratch register.|
|0x0003|0x000c|REG_CONFIG|||Version and Scratch Registers|
||[0]|IQCORRECTION_DISABLE|RO|0x0|If set, indicates that the IQ Correction module was not implemented. (as a result of a configuration of the IP instance)|
||[1]|DCFILTER_DISABLE|RO|0x0|If set, indicates that the DC Filter module was not implemented. (as a result of a configuration of the IP instance)|
||[2]|DATAFORMAT_DISABLE|RO|0x0|If set, indicates that the Data Format module was not implemented. (as a result of a configuration of the IP instance)|
||[3]|USERPORTS_DISABLE|RO|0x0|If set, indicates that the logic related to the User Data Format (e.g. decimation) was not implemented. (as a result of a configuration of the IP instance)|
||[4]|MODE_1R1T|RO|0x0|If set, indicates that the core was implemented in 1 channel mode. (e.g. refer to AD9361 data sheet)|
||[5]|DELAY_CONTROL_DISABLE|RO|0x0|If set, indicates that the delay control is disabled for this IP. (as a result of a configuration of the IP instance)|
||[6]|DDS_DISABLE|RO|0x0|If set, indicates that the DDS is disabled for this IP. (as a result of a configuration of the IP instance)|
||[7]|CMOS_OR_LVDS_N|RO|0x0|CMOS or LVDS mode is used for the interface. (as a result of a configuration of the IP instance)|
||[8]|PPS_RECEIVER_ENABLE|RO|0x0|If set, indicates the PPS receiver is enabled. (as a result of a configuration of the IP instance)|
||[9]|SCALECORRECTION_ONLY|RO|0x0|If set, indicates that the IQ Correction module implements only scale correction. IQ correction must be enabled. (as a result of a configuration of the IP instance)|
|0x0004|0x0010|REG_PPS_IRQ_MASK|||PPS Interrupt mask|
||[0]|PPS_IRQ_MASK|RW|0x1|Mask bit for the 1PPS receiver interrupt|
|0x0007|0x001c|REG_FPGA_INFO|||FPGA device information Intel encoded values Xilinx encoded values|
||[31:24]|FPGA_TECHNOLOGY|RO|0x0|Encoded value describing the technology/generation of the FPGA device (arria 10/7series)|
||[23:16]|FPGA_FAMILY|RO|0x0|Encoded value describing the family variant of the FPGA device(e.g., SX, GX, GT or zynq, kintex, virtex)|
||[15:8]|SPEED_GRADE|RO|0x0|Encoded value describing the FPGA's speed-grade|
||[7:0]|DEV_PACKAGE|RO|0x0|Encoded value describing the device package. The package might affect high-speed interfaces|

### ADC Common (axi_ad*)
|Address|Bits|Name|Type|Default|Description|
|---|---|---|---|---|---|
|DWORD|BYTE|||||
|0x0010|0x0040|REG_RSTN|||ADC Interface Control & Status|
||[2]|CE_N|RW|0x0|Clock enable, default is enabled(0x0). An inverse version of the signal is exported out of the module to control clock enables|
||[1]|MMCM_RSTN|RW|0x0|MMCM reset only (required for DRP access). Reset, default is IN-RESET (0x0), software must write 0x1 to bring up the core.|
||[0]|RSTN|RW|0x0|Reset, default is IN-RESET (0x0), software must write 0x1 to bring up the core.|
|0x0011|0x0044|REG_CNTRL|||ADC Interface Control & Status|
||[3]|SYNC|RW|0x0|Initialize synchronization between multiple ADCs|
||[2]|R1_MODE|RW|0x0|Select number of RF channels 1 (0x1) or 2 (0x0).|
||[1]|DDR_EDGESEL|RW|0x0|Select rising edge (0x0) or falling edge (0x1) for the first part of a sample (if applicable) followed by the successive edges for the remaining parts. This only controls how the sample is delineated from the incoming data post DDR registers.|
||[0]|PIN_MODE|RW|0x0|Select interface pin mode to be clock multiplexed (0x1) or pin multiplexed (0x0). In clock multiplexed mode, samples are received on alternative clock edges. In pin multiplexed mode, samples are interleaved or grouped on the pins at the same clock edge.|
|0x0015|0x0054|REG_CLK_FREQ|||ADC Interface Control & Status|
||[31:0]|CLK_FREQ[31:0]|RO|0x0000|Interface clock frequency. This is relative to the processor clock and in many cases is 100MHz. The number is represented as unsigned 16.16 format. Assuming a 100MHz processor clock the minimum is 1.523kHz and maximum is 6.554THz. The actual interface clock is CLK_FREQ * CLK_RATIO (see below). Note that the actual sampling clock may not be the same as the interface clock- software must consider device specific implementation parameters to calculate the final sampling clock.|
|0x0016|0x0058|REG_CLK_RATIO|||ADC Interface Control & Status|
||[31:0]|CLK_RATIO[31:0]|RO|0x0000|Interface clock ratio - as a factor actual received clock. This is implementation specific and depends on any serial to parallel conversion and interface type (ddr/sdr/qdr).|
|0x0017|0x005c|REG_STATUS|||ADC Interface Control & Status|
||[3]|PN_ERR|RO|0x0|If set, indicates pn error in one or more channels.|
||[2]|PN_OOS|RO|0x0|If set, indicates pn oos in one or more channels.|
||[1]|OVER_RANGE|RO|0x0|If set, indicates over range in one or more channels.|
||[0]|STATUS|RO|0x0|Interface status, if set indicates no errors. If not set, there are errors, software may try resetting the cores.|
|0x0018|0x0060|REG_DELAY_CNTRL (Deprecated from version 9)|||ADC Interface Control & Status|
||[17]|DELAY_SEL|RW|0x0|Delay select, a 0x0 to 0x1 transition in this register initiates a delay access controlled by the registers below.|
||[16]|DELAY_RWN|RW|0x0|Delay read (0x1) or write (0x0), the delay is accessed directly (no increment or decrement) with an address corresponding to each pin, and data corresponding to the total delay.|
||[15:8]|DELAY_ADDRESS[7:0]|RW|0x00|Delay address, the range depends on the interface pins, data pins are usually at the lower range.|
||[4:0]|DELAY_WDATA[4:0]|RW|0x0|Delay write data, a value of 1 corresponds to (1/200)ns for most devices.|
|0x0019|0x0064|REG_DELAY_STATUS (Deprecated from version 9)|||ADC Interface Control & Status|
||[9]|DELAY_LOCKED|RO|0x0|Indicates delay locked (0x1) state. If this bit is read 0x0, delay control has failed to calibrate the elements.|
||[8]|DELAY_STATUS|RO|0x0|If set, indicates busy status (access pending). The read data may not be valid if this bit is set.|
||[4:0]|DELAY_RDATA[4:0]|RO|0x0|Delay read data, current delay value in the elements|
|0x001A|0x0068|REG_SYNC_STATUS|||ADC Synchronization Status register|
||[0]|ADC_SYNC|RO|0x0|ADC synchronization status. Will be set to 1 after the synchronization has been completed|
|0x001C|0x0070|REG_DRP_CNTRL|||ADC Interface Control & Status|
||[28]|DRP_RWN|RW|0x0|DRP read (0x1) or write (0x0) select (does not include GTX lanes). NOT-APPLICABLE if DRP_DISABLE is set (0x1).|
||[27:16]|DRP_ADDRESS[11:0]|RW|0x00|DRP address, designs that contain more than one DRP accessible primitives have selects based on the most significant bits (does not include GTX lanes). NOT-APPLICABLE if DRP_DISABLE is set (0x1).|
||[15:0]|RESERVED[15:0]|RO|0x0000|Reserved for backward compatibility.|
|0x001D|0x0074|REG_DRP_STATUS|||ADC Interface Control & Status|
||[17]|DRP_LOCKED|RO|0x0|If set indicates that the DRP has been locked.|
||[16]|DRP_STATUS|RO|0x0|If set indicates busy (access pending). The read data may not be valid if this bit is set (does not include GTX lanes). NOT-APPLICABLE if DRP_DISABLE is set (0x1).|
||[15:0]|RESERVED[15:0]|RO|0x00|Reserved for backward compatibility.|
|0x001E|0x0078|REG_DRP_WDATA|||ADC DRP Write Data|
||[15:0]|DRP_WDATA[15:0]|RW|0x00|DRP write data (does not include GTX lanes). NOT-APPLICABLE if DRP_DISABLE is set (0x1).|
|0x001F|0x007c|REG_DRP_RDATA|||ADC DRP Read Data|
||[15:0]|DRP_RDATA[15:0]|RO|0x00|DRP read data (does not include GTX lanes).|
|0x0022|0x0088|REG_UI_STATUS|||User Interface Status|
||[2]|UI_OVF|RW1C|0x0|User Interface overflow. If set, indicates an overflow occurred during data transfer at the user interface (FIFO interface). Software must write a 0x1 to clear this register bit.|
||[1]|UI_UNF|RW1C|0x0|User Interface underflow. If set, indicates an underflow occurred during data transfer at the user interface (FIFO interface). Software must write a 0x1 to clear this register bit.|
||[0]|UI_RESERVED|RW1C|0x0|Reserved for backward compatibility.|
|0x0028|0x00a0|REG_USR_CNTRL_1|||ADC Interface Control & Status|
||[7:0]|USR_CHANMAX[7:0]|RW|0x00|This indicates the maximum number of inputs for the channel data multiplexers. User may add different processing modules post data capture as another input to this common multiplexer. NOT-APPLICABLE if USERPORTS_DISABLE is set (0x1).|
|0x0029|0x00a4|REG_ADC_START_CODE|||ADC Synchronization start word|
||[31:0]|ADC_START_CODE[31:0]|RW|0x00000000|This sets the startcode that is used by the ADCs for synchronization NOT-APPLICABLE if START_CODE_DISABLE is set (0x1).|
|0x002E|0x00b8|REG_ADC_GPIO_IN|||ADC GPIO inputs|
||[31:0]|ADC_GPIO_IN[31:0]|RO|0x00000000|This reads auxiliary GPI pins of the ADC core|
|0x002F|0x00bc|REG_ADC_GPIO_OUT|||ADC GPIO outputs|
||[31:0]|ADC_GPIO_OUT[31:0]|RW|0x00000000|This controls auxiliary GPO pins of the ADC core NOT-APPLICABLE if GPIO_DISABLE is set (0x1).|
|0x0030|0x00c0|REG_PPS_COUNTER|||PPS Counter register|
||[31:0]|PPS_COUNTER[31:0]|RO|0x00000000|Counts the core clock cycles (can be a device clock or interface clock) between two 1PPS pulse.|
|0x0031|0x00c4|REG_PPS_STATUS||PPS Status register|
||[0]|PPS_STATUS|RO|0x0|If this bit is asserted there is no incomming 1PPS signal. Maybe the source is out of sync or it's not active.

### ADC Channel (axi_ad*)
|Address|Bits|Name|Type|Default|Description|
|---|---|---|---|---|---|
|DWORD|BYTE|||||
|0x0100|0x0400|REG_CHAN_CNTRL|||ADC Interface Control & Status|
||[11]|ADC_LB_OWR|RW|0x0|If set, forces ADC_DATA_SEL to 1, enabling data loopback|
||[10]|ADC_PN_SEL_OWR|RW|0x0|If set, forces ADC_PN_SEL to 0x9, device specific pn (e.g. ad9361) If both ADC_PN_TYPE_OWR and ADC_PN_SEL_OWR are set, they are ignored|
||[9]|IQCOR_ENB|RW|0x0|if set, enables IQ correction or scale correction. NOT-APPLICABLE if IQCORRECTION_DISABLE is set (0x1).|
||[8]|DCFILT_ENB|RW|0x0|if set, enables DC filter (to disable DC offset, set offset value to 0x0). NOT-APPLICABLE if DCFILTER_DISABLE is set (0x1).|
||[6]|FORMAT_SIGNEXT|RW|0x0|if set, enables sign extension (applicable only in 2's complement mode). The data is always sign extended to the nearest byte boundary. NOT-APPLICABLE if DATAFORMAT_DISABLE is set (0x1).|
||[5]|FORMAT_TYPE|RW|0x0|Select offset binary (0x1) or 2's complement (0x0) data type. This sets the incoming data type and is required by the post processing modules for any data conversion. NOT-APPLICABLE if DATAFORMAT_DISABLE is set (0x1).|
||[4]|FORMAT_ENABLE|RW|0x0|Enable data format conversion (see register bits above). NOT-APPLICABLE if DATAFORMAT_DISABLE is set (0x1).|
||[3]|RESERVED|RO|0x0|Reserved for backward compatibility.|
||[2]|RESERVED|RO|0x0|Reserved for backward compatibility.|
||[1]|ADC_PN_TYPE_OWR|RW|0x0|If set, forces ADC_PN_SEL to 0x1, modified pn23 If both ADC_PN_TYPE_OWR and ADC_PN_SEL_OWR are set, they are ignored|
||[0]|ENABLE|RW|0x0|If set, enables channel. A 0x0 to 0x1 transition transfers all the control signals to the respective channel processing module. If a channel is part of a complex signal (I/Q), even channel is the master and the odd channel is the slave. Though a single control is used, both must be individually selected.|
|0x0101|0x0404|REG_CHAN_STATUS|||ADC Interface Control & Status|
||[2]|PN_ERR|RW1C|0x0|PN errors. If set, indicates spurious mismatches in sync state. This bit is cleared if OOS is set and is only indicates errors when OOS is cleared.|
||[1]|PN_OOS|RW1C|0x0|PN Out Of Sync. If set, indicates an OOS status. OOS is set, if 64 consecutive patterns mismatch from the expected pattern. It is cleared, when 16 consecutive patterns match the expected pattern.|
||[0]|OVER_RANGE|RW1C|0x0|If set, indicates over range. Note that over range is independent of the data path, it indicates an over range over a data transfer period. Software must first clear this bit before initiating a transfer and monitor afterwards.|
|0x0104|0x0410|REG_CHAN_CNTRL_1|||ADC Interface Control & Status|
||[31:16]|DCFILT_OFFSET[15:0]|RW|0x0000|DC removal (if equipped) offset. This is a 2's complement number added to the incoming data to remove a known DC offset. NOT-APPLICABLE if DCFILTER_DISABLE is set (0x1).|
||[15:0]|DCFILT_COEFF[15:0]|RW|0x0000|DC removal filter (if equipped) coefficient. The format is 1.1.14 (sign, integer and fractional bits). NOT-APPLICABLE if DCFILTER_DISABLE is set (0x1).|
|0x0105|0x0414|REG_CHAN_CNTRL_2|||ADC Interface Control & Status|
||[31:16]|IQCOR_COEFF_1[15:0]|RW|0x0000|IQ correction (if equipped) coefficient. If scale & offset is implemented, this is the scale value and the format is 1.1.14 (sign, integer and fractional bits). If matrix multiplication is used, this is the channel I coefficient and the format is 1.1.14 (sign, integer and fractional bits). If SCALECORRECTION_ONLY is set, this implements the scale value correction for the current channel with the format 1.1.14 (sign, integer and fractional bits). NOT-APPLICABLE if IQCORRECTION_DISABLE is set (0x1).|
||[15:0]|IQCOR_COEFF_2[15:0]|RW|0x0000|IQ correction (if equipped) coefficient. If scale & offset is implemented, this is the offset value and the format is 2's complement. If matrix multiplication is used, this is the channel Q coefficient and the format is 1.1.14 (sign, integer and fractional bits). NOT-APPLICABLE if IQCORRECTION_DISABLE is set (0x1).|
|0x0106|0x0418|REG_CHAN_CNTRL_3|||ADC Interface Control & Status|
||[19:16]|ADC_PN_SEL[3:0]|RW|0x0|Selects the PN monitor sequence type (available only if ADC supports it). <br> - 0x0: pn9a (device specific, modified pn9) <br> - 0x1: pn23a (device specific, modified pn23) <br> - 0x4: pn7 (standard O.150) <br> - 0x5: pn15 (standard O.150) <br> - 0x6: pn23 (standard O.150) <br> - 0x7: pn31 (standard O.150) <br> - 0x9: pnX (device specific, e.g. ad9361) <br> - 0x0A: Nibble ramp (Device specific e.g. adrv9001) <br> - 0x0B: 16 bit ramp (Device specific e.g. adrv9001)|
||[3:0]|ADC_DATA_SEL[3:0]|RW|0x0|Selects the data source to DMA. 0x0: input data (ADC) 0x1: loopback data (DAC)|
|0x0108|0x0420|REG_CHAN_USR_CNTRL_1|||ADC Interface Control & Status|
||[25]|USR_DATATYPE_BE|RO|0x0|The user data type format- if set, indicates big endian (default is little endian). NOT-APPLICABLE if USERPORTS_DISABLE is set (0x1).|
||[24]|USR_DATATYPE_SIGNED|RO|0x0|The user data type format- if set, indicates signed (2's complement) data (default is unsigned). NOT-APPLICABLE if USERPORTS_DISABLE is set (0x1).|
||[23:16]|USR_DATATYPE_SHIFT[7:0]|RO|0x00|The user data type format- the amount of right shift for actual samples within the total number of bits. NOT-APPLICABLE if USERPORTS_DISABLE is set (0x1).|
||[15:8]|USR_DATATYPE_TOTAL_BITS[7:0]|RO|0x00|The user data type format- number of total bits used for a sample. The total number of bits must be an integer multiple of 8 (byte aligned). NOT-APPLICABLE if USERPORTS_DISABLE is set (0x1).|
||[7:0]|USR_DATATYPE_BITS[7:0]|RO|0x00|The user data type format- number of bits in a sample. This indicates the actual sample data bits. NOT-APPLICABLE if USERPORTS_DISABLE is set (0x1).|
|0x0109|0x0424|REG_CHAN_USR_CNTRL_2|||ADC Interface Control & Status|
||[31:16]|USR_DECIMATION_M[15:0]|RW|0x0000|This holds the user decimation M value of the channel that is currently being selected on the multiplexer above. The total decimation factor is of the form M/N. NOT-APPLICABLE if USERPORTS_DISABLE is set (0x1).|
||[15:0]|USR_DECIMATION_N[15:0]|RW|0x0000|This holds the user decimation N value of the channel that is currently being selected on the multiplexer above. The total decimation factor is of the form M/N. NOT-APPLICABLE if USERPORTS_DISABLE is set (0x1).|
|0x0110|0x0440|REG_*|||Channel 1, similar to register 0x100 to 0x10f.|
|0x0120|0x0480|REG_*|||Channel 2, similar to register 0x100 to 0x10f.|
|0x01F0|0x07c0|REG_*|||Channel 15, similar to register 0x100 to 0x10f.|
### DAC Common (axi_ad*)

### DAC Channel (axi_ad*)

### IO Delay Control (axi_ad*)

### Transceiver TDD Control (axi_ad*)



==== Physical Interface ====

The following operation modes are supported by the physical layer.  CMOS (CSSI)  and LVDS (LSSI) selection is done through synthes parameter. Other parameter (column B, G, H) can be run time modified preferably while the core is in reset. 


^ A             ^ B  ^ C       ^ D       ^ E       ^ F      ^ G        ^ H ^
| CSSI 1-lane   | 1  | 32      | 80      | 80      | 2.5    | SDR      | 8 |
| CSSI 1-lane   | 1  | 32      | 160     | 80      | 5      | DDR      | 4 |
| CSSI 4-lane   | 4  | 8       | 80      | 80      | 10     | SDR      | 2 |
| CSSI 4-lane   | 4  | 8       | 160     | 80      | 20     | DDR      | 1 |
| LSSI 1-lane   | 1  | 32      | 983.04  | 491.52  | 30.72  | DDR      | 4 |
| LSSI 2-lane   | 2  | 16      | 983.04  | 491.52  | 61.44  | DDR      | 2 |

Columns description:
  * A - SSI Modes
  * B - Data Lanes Per Channel
  * C - Serialization factor Per data lane
  * D - Max data lane rate(MHz)
  * E - Max Clock rate (MHz)
  * F - Max Sample Rate for I/Q (MHz)
  * G - Data Type
  * H - DDS Rate


=== Configure DAC common interface ===


Register  **0x0048	REG_CNTRL_2**  \\

  * [12:8] - NUM_LANES (**new**) -  number of active lanes (1 : CSSI 1-lane, LSSI 1-lane, 2 : LSSI 2-lane, 4 : CSSI 4-lane) 
  * [16] - SDR_DDR_N  (**new**) - interface type (1 represents SDR, 0 represents DDR)


Register  **0x04c  REG_RATECNTRL **  \\

  * [7:0] RATE - must be set according to column H of the table



=== Configure ADC common interface ===



Register  **0x0044	REG_CNTRL** \\

  * [12:8] - NUM_LANES (**new**) -  number of active lanes (1 : CSSI 1-lane, LSSI 1-lane, 2 : LSSI 2-lane, 4 : CSSI 4-lane) 
  * [16] - SDR_DDR_N (**new**) - interface type ( 1 represents SDR, 0 represents DDR)

==== Requirements ====

  * Rx1 clock and Rx2 clock should be length matched
  * Clock and data in SSI interface must be length matched
==== Physical interface ====


=== RX Component mode === 

For Rx interfaces the source synchronous associated clock is used to sample the input data. Software configuration is required described in [[resources:eval:user-guides:adrv9002:axi_adrv9002#configure_adc_common_interface|Configure ADC common interface]] section. 
Input delays of the FPGA or output delays of the ADRV9001 can be tuned by software for optimize sampling.

{{ :resources:eval:user-guides:adrv9002:rxcomponentmodephy.png?nolink |}}

=== TX Using dedicated clock === 

For Tx interfaces the clock received from the transceiver is used to drive the output data. Software configuration is required for clock rate selection described in [[resources:eval:user-guides:adrv9002:axi_adrv9002#configure_dac_common_interface|Configure DAC common interface]] section. 
Input delays of the ADRV9001 can be tuned by software for optimize sampling.
