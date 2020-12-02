## AD7768 IF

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
