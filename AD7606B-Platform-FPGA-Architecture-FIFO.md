The axi_ad7616_maxis2wrfifo module receives 128-bit parallel 8channel adc_data of AD7606B with valid and sync signal on its  `m_axis_data` along with `m_axis_valid` and `m_axis_sync`from SPI_Engine offload module and converts it into proper aligned FIFO write interface signal of 128-bit parallel `fifo_wr_data` along with its `fifo_wr_en` and `fifo_wr_sync` signal for interfacing with DMA fifo source interface

<br>
 
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad7606b/max_fifo.png" hspace="40" width="400" />  

<br><br>
## Files 
| Name |  Description | 
|:--|:--|  
| [axi_ad7616_maxis2wrfifo.v][2] | Verilog source | 

<br>

## Interface parameters  

| Name  | Description |
|:--|:--|
| DATA_WIDTH  | Setting data width of data channel |
| ADC_TYPE | selecting ADC type for data allingment, `1` selects ADC AD7606B|


<br>

***

__[Return to AD7606B FPGA axi_ad7606b Architecture](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7606B-Platform-FPGA-Architecture-axi_ad7606b)__

<br>  

<table><tr><td border="0"><i>Information on this site was obtained from</i></td><td>
<a href="https://wiki.analog.com/"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/></a></td></tr></table>

[2]: https://github.com/ArrowElectronics/hdl/blob/R18.1_TE_DSD_1.3/library/axi_ad7616_06b/axi_ad7616_maxis2wrfifo.v