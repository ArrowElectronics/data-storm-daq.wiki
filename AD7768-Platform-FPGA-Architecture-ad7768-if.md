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
| clk_in |  ADC conversion data clock. Clocks conversion data from the AD7768 to the digital host (FPGA)). It is synchronous with `ready_in` and any conversion data signal on `data_in[7:0]` derived from the `MCLK` signal (offchip), as either 1/2, 1/4, 1/8, or full rate clock. |
| adc_valid | Channel data interleaved and aligned |
| adc_clk | ADC conversion data clock, `clk_in`, reassigned |
| adc_data[31:0] | Interleaved/sequenced and aligned adc channel data to the ad7768 dma |
| up_status_clr[35:0] | Channel Status Clear |
| up_status[35:0] | Channel Status (gated by an enable and valid) |
| up_crc_enable | Enable Cyclic Redundancy Checkwhen in SPI control mode |
| up_crc_4_or_16_n | Receive a CRC message per channel every 4 samples when high, every 16 samples when low |
| up_format[1:0] | Format Selection. These signals set the number of conversion data signals(`data_in`) used to output ADC conversion data. |
| up_sshot | Single shot mode. One-shot mode conversion mode operation when high. Standard conversion mode otherwise.|

  
### Theory of Operation   

#### Data interface  

The data interface format is determined by the up_format signals. The logical state of FORMATx on the AD7768 is read on power-
up and determines how many data lines (`data_in`) the ADC conversions are received on.
Because the FORMATx pins are read on power-up of the
AD7768 and the device remains in this output configuration,
this function must always be hardwired and cannot be altered
dynamically. Table 33, Figure 95, Figure 96, and Figure 98 show the formatting configuration for the digital output pins on the

#### up_format Truth Table

| up_format[1] | up_format[0] | Description |
|:--|:--|:-------------|
| 0 | 0 | Each ADC channel is on its own dedicated signal.  `data_in[7]` and `data_in[6]` are in use. |
| 0 | 1 | The ADCs share data_in[0] and data_in[1] signals.  Channel 0 to channel 3 are on data_in[0].  Channels 4 to 7 are on data_in[1].  The ADC channels are time-division multiplexed (TDM) on the inputs.  `data_in[7]` and `data_in[6]` are in use. |
| 1 | X | All channels TDM'd on `data_in[0]`.  Only `data_in[0]` is in use. |
 

[1]: https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad7768/AD7768-7768-4.pdf