The AD469x_pack module receives the 16 channels of 16-bit `adc_data_n` along with their individual `adc_valid_n` signals and packs them into a single 256 bit bus.

The packing is dependent on which channels are enabled. The enables are driven from memory-mapped registers in the __axi_AD469x_adc__ module.

<br>
 
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad7606b/ad7606b_pack.png" hspace="40" width="400" />  

<br><br>
Below, are examples of packing ADC data.

<br>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad7606b/ad7606b_pack_example.png" hspace="40" width="800" />  


<br>

***

__[Return to AD469x FPGA Architecture](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD469x-Platform-FPGA-Architecture)__

<br>  

<table><tr><td border="0"><i>Information on this site was obtained from</i></td><td>
<a href="https://wiki.analog.com/"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/></a></td></tr></table>
