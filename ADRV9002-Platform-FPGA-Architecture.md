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

### ADC Channel (axi_ad*)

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
