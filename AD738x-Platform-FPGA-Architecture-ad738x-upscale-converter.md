# upscale_converter_2

The ad738x_dma accepts the source interface data width in power of 2 i.e 8/16/32/64/128/256 bit. The `offload_sdi_data` from [SPI Engine Offload Module](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD738x-Platform-FPGA-Architecture-SPI-Engine-Offload-Module) for each channel is either of 18/16/14/12 bit data width. **Upscale Converter_2** appends this `offload_sdi_data` with zero padding to match with `dma` source interface data width.
Here in ad738x any ADC max resolution  >16bit is upscaled to 32bit whereas resolution  =<16bit is upscaled to 16bit for each channel. There are total two channels for AD738x family.

The interface for the  upscale_converter_2 module in the Cyclone V FPGA.  The block diagram is shown here: 

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad738x/ad738x_upscale_converter_2.png" hspace="40" width="350" />  

This module receives 2 channels of conversion data from the AD738x on the `offload_sdi_data` bus from [SPI Engine Offload Module](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD738x-Platform-FPGA-Architecture-SPI-Engine-Offload-Module) on `s_axis` bus with its ready and valid signal. This data is then upscaled to the respective dma source datawidth and forwarded to `dma` on `m_axis`. The AD738x family ADC has a resolution boost feature which increases ADC bit resolution by 2. This increase in 2 bit is handled by upscale_converter_2 with the help of `bit_2_shift` signal. This signal is controlled through a gpio pin.

## Files 
| Name |  Description | 
|:--|:--|  
| [util_axis_upscale_2.v][2] | Verilog source | 
| [util_axis_upscale_v2_0_hw.tcl][3] | Platform designer tcl file for upscale converter |


<br>  

## Interface parameters  

| Name  | Description |
|:--|:--|
| NUM_OF_CHANNELS | Setting number of (ADC) data channels |
| DATA_WIDTH  | Size of data bus from source interface|
| UDATA_WIDTH  | Size of data bus for destination interface|

<br>  

## Interface Signals  

| Name  | Description |
|:--|:--|
| clk |  Clk signal for upscale_converter_2 |
| resetn| Active low reset signal for upscale_converter_2|
| s_axis_data| Source interface data bus, parameter `DATA_WIDTH` & `NUM_OF_CHANNELS` controls the bus width|
| s_axis_valid| Data valid signal from Source interface  |
| s_axis_ready | Ready signal to Source interface|
| m_axis_data| Destination interface data bus, parameter `UDATA_WIDTH` & `NUM_OF_CHANNELS` controls the bus width|
| m_axis_valid| Data valid signal for Destination interface  |
| m_axis_ready | Ready signal from Destination interface|
| bit_2_shift| Setting shift signal `High` adjust 2bit lower resolution data on current Source interface data bus width|
 


***

__[Return to AD738x FPGA Architecture](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD738x-Platform-FPGA-Architecture)__

<br>  

<table><tr><td border="0"><i>Information on this site was obtained from</i></td><td>
<a href="https://wiki.analog.com/"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/></a></td></tr></table>

[2]: https://github.com/ArrowElectronics/hdl/blob/R20.1_TE_DSD_1.0/library/util_axis_upscale_2/util_axis_upscale_2.v
[3]: https://github.com/ArrowElectronics/hdl/blob/R20.1_TE_DSD_1.0/library/util_axis_upscale_2/util_axis_upscale_v2_0_hw.tcl
