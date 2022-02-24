The Data_Capture module receives the 2 channels of 24-bit `adc_data` along with `adc_valid` signals and packs them into a single 64bit bus.

The packing is dependent on which channels are enabled. The enables are driven from memory-mapped registers in the __axi_ad463x_adc axi_adc_core module.

<br>
 
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad469x/ad469x_pack.png" hspace="40" width="400" />  

<br><br>
Below, are examples of packing ADC data.

<br>

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad469x/ad469x_pack_example.png" hspace="40" width="800" />  


<br>

***

__[Return to AD463x FPGA Architecture](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD463x-Platform-FPGA-Architecture)__

<br>  

<table><tr><td border="0"><i>Information on this site was obtained from</i></td><td>
<a href="https://wiki.analog.com/"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/></a></td></tr></table>
