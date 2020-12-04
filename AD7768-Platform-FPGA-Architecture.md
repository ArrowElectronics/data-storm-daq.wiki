# **_Under construction_**
# AD7768 FPGA Architecture  

 The AD7768 digital host consists of DSP (digital signal processor), or an FPGA (Field Programmable Gate Array), as depicted below. Here we use the Intel Cyclone V SoC FPGA with a dual core ARM Cortex A9 hard processor system (HPS) with the embedded Analog Devices ad7768_if IP block.
 
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad7768/ad7768_fpga_bd.png" width="900" />

## Interfaces  
  
The Intel Cyclone V SoC FPGA is the digital host for the AD7768 ADCs.  It implements various interfaces and modules for control, status, dma, conversion data and host processing. Additionally, there are external peripheral interfaces implemented in the FPGA.  The contents of the FPGA are as follows:  
  
 
* [AD7768 I/F module](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7768-Platform-FPGA-Architecture-ad7768-if)
*  [SPI contoller](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7768-Platform-FPGA-Architecture-spi_interface) : Serial Peripheral Interface  for writing to register map in AD7768 when in SPI control mode   
* [GPIO](#gpio)
* [DMA](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7768-Platform-FPGA-Architecture-ad7768-dma)
* [HDMI](#HDMI)
* [USB](#USB)
* [GMAC](#GMAC)
* [UART](#uart)
* [FMC](#fmc)  
* [HPS](#hps)
  
<br>  

## FPGA I/O

### HPS DDR Controller I/O 
| Name | Direction | Description |
|:----------------|:-------|:------------------------------------------|
| sys_clk         | input  | main clock                                |
| ddr3_a[15:0]    | output | HPS DDR3 Address bus                      |
| ddr3_ba[2:0]    | output | HPS DDR3 Bank Address                     | 
| ddr3_reset_n    | output | HPS DDR3 acvite low Reset                 |
| ddr3_ck_p       | output | HPS DDR3 Differential clock positive rail |
| ddr3_ck_n       | output | HPS DDR3 Differential clock negative rail |
| ddr3_cke        | output | HPS DDR3 clock enable                     |
| ddr3_cs_n       | output | HPS DDR3 active-low chip select           | 
| ddr3_ras_n      | output | HPS DDR3 active-low row address strobe    |
| ddr3_cas_n      | output | HPS DDR3 active-low column address strobe |
| ddr3_we_n       | output | HPS DDR3 active-low write enable          |
| ddr3_dq[31:0]   | inout  | HPS DDR3 32-bit bidirectional data bus    |
| ddr3_dqs_p[3:0] | inout  | HPS DDR3 4-bit bidir differential data strobe positive rail |
| ddr3_dqs_n[3:0] | inout  | HPS DDR3 4-bit bidir differential data strobe negative rail | 
| ddr3_dm[3:0]    | inout  | HPS DDR3 4-bit bidir data mask                   |
| ddr3_odt        | output | HPS DDR3 on-die termination               |
| ddr3_rzq        | output | HPS DDR3 output drive calibration (to RZQ resistor) | 
 



### GPIO   

### HDMI

### USB

### Ethernet  

