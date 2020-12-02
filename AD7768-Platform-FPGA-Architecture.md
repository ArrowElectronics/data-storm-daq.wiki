# **_Under construction_**
# AD7768 FPGA Architecture  

 The AD7768 digital host consists of DSP (digital signal processor), or an FPGA (Field Programmable Gate Array), as depicted below. Here we use the Intel Cyclone V SoC FPGA with a dual core ARM Cortex A9 hard processor system (HPS) with the embedded Analog Devices ad7768_if IP block.
 
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad7768/ad7768_fpga_bd.png" width="900" />

## Interfaces  
  
The Intel Cyclone V SoC FPGA implements various interfaces via submodules to transport carrier data and control/status information between the AD7768 and the digital host.  Additionally, there are external peripheral interfaces implemented in the FPGA.   These interfaces are:  
  
_Note:  make these sub-pages, due to content creep?_  

* [AD7768 IF](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7768-Platform-FPGA-Architecture-ad7768-if)
*  [SPI](#SPI-interface) : Serial Peripheral Interface  for writing to register map in AD7768 when in SPI control mode   
* [GPIO](#gpio)
* [DMA](#DMA)
* [HDMI](#HDMI)
* [USB](#USB)
* [GMAC](#GMAC)
* [UART](#uart)
* [FMC](#fmc)  
* [HPS](#hps)
  
<br>  

<!-- 

### AD7768 IF

The Analog Devices' AD7768 is an 8-channel simultaneous-sampling sigma-delta (Σ-Δ) analog-to-digital
converter (ADC), with a Σ-Δ modulator and digital filter per channel, enabling synchronized sampling of ac and dc signals.  
(For detailed operation and specifications refer to the [datasheet][1].)  

The interface for the AD7768's digital host is the ad7768_if module in the Cyclone V FPGA.  The block diagram is shown here: 

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad7768/ad7768_if.png" width="350" />  

This module receives 8 channels of conversion data from the AD7768 on the `data_in` bus.  This data is synchronous to `clk_in `and framed by `ready_in`.    

### Files ?
| Name |  Description | 
|:--|:--|  
| ad7768_if.v | Verilog source |  

<br>  

### Interface Signals  

| Name  | Description |
|:--|:--|
| data_in[7] | ADC conversion Data In 7 ([note][2]) |
| data_in[6] | ADC conversion Data In 6 ([note][3]) |
| data_in[5:0] | ADC conversion Data In 5 down to 0 |
| ready_in | Data Ready In. A periodic signal framing the conversion results from the eight ADC, synchronous to clk_in and data_in[7:0] |
| clk_in |  ADC Conversion Data Clock. Clocks conversion data from the AD7768 to the digital host (FPGA)). It is synchronous with ready_in and any conversion data signal on data_in[7:0] derived from the MCLK signal (not on the FPGA). |
| adc_valid | |
| adc_clk | |
| adc_data[31:0] | |
| up_status_clk[35:0] |  |
| up_crc_enable | |
| up_crc_4_or_16_n |  |
| up_format[1:0] | |
| up_sshot | | 

  
### Theory of Operation  
-->  

### SPI Interface  

SPI interface for writing to register map in AD7768 when in spi control mode     

The AD7768 has a 4-wire SPI interface that is compatible with QSPI™, MICROWIRE®, and DSPs. The interface  
operates in SPI Mode 0. In SPI Mode 0, SCLK idles low, the falling edge of CSE clocks out the MSB, the falling edge of SCLK  
is the drive edge, and the rising edge of SCLK is the sample edge. This means that data is clocked out on the falling/drive  
edge and data is clocked in on the rising/sample edge. 
  
The SPI serial control interface of the AD7768 is an independent path for controlling and monitoring the AD7768. There is no  
direct link to the data interface. The timing of MCLK and DCLK is not directly related to the timing of the SPI control
interface. However, the user must ensure that the SPI reads and writes satisfy the minimum t30 specification (see Table 4 and
Table 6) so that the AD7768/AD7768-4 can detect changes to the register map.  SPI access is ignored during the period immediately after a  
reset. Allow the full ADC start-up time after reset (see Table 1) to elapse before accessing the AD7768/AD7768-4 over the SPI  
interface.   

### GPIO   

### ADC Data  
Data bus for conversion data    


one-shot  

formatx  



### DMA

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad7768/ad7768_dma.png" width="350" />


### HDMI

### USB

### Ethernet  

[1]: https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad7768/AD7768-7768-4.pdf