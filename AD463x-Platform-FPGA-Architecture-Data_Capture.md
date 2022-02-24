The Data_Capture module receives the 2 channels of 24-bit `adc_data` along with `adc_valid` signals and  them into a single 64bit bus.

For Data_Capture input are No. of Lanes, Clk and Data . Then according to number of lanes that is i.e 1-Lane, 2-Lane and 4-Lane we get output data .
Then that data is given to data Rearrange. When valid signal is active we get output of Data Rearrange .
<br>
 
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad463x/ad463x_fpga_architecture_datacapture_2.png" hspace="40" width="800" />  

The enables are driven from memory-mapped registers in the axi_ad463x_adc and axi_adc_core module.

<br>

Below, block diagram shows the working of SDR and DDR. According to Enable signal applied to select SDR and DDR. 

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad463x/ad463x_fpga_architecture_datacapture.png" hspace="40" width="800" />  


<br>

***

__[Return to AD463x FPGA Architecture](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD463x-Platform-FPGA-Architecture)__

<br>  

<table><tr><td border="0"><i>Information on this site was obtained from</i></td><td>
<a href="https://wiki.analog.com/"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/></a></td></tr></table>
