1. Source the environment   

        $ source ~/gcc-linaro/gcc-linaro-5.5.0-2017.10-x86_64_arm-linux-gnueabi/env.sh  
  
2. Clone the git repo 

        $ cd ~/ad738x
        $ git clone https://github.com/ArrowElectronics/linux.git 
  
3. Change into the new repo  
  
        $ cd linux  

4. Check out the Altera 4.19 branch  
  
        $ git checkout altera_4.19 
  
5. Set the defconfig  

        $ make socfpga_tei0022_adi_defconfig  
  
6. Build the kernel  
  
        $ make zImage  
  
7. Build the device tree blob  

* To build the device tree blob for AD7380/AD7383/AD7386

        $ make socfpga_cyclone5_tei0022_02_axi_hdmi_ad7380.dtb 

* To build the device tree blob for AD7381/AD7384/AD7387/AD7388

        $ make socfpga_cyclone5_tei0022_02_axi_hdmi_ad7381.dtb 
<br>
8. Review the device tree source file

_**NOTE:** Device tree source for AD7380 is compatible with AD7383 and AD7386. To build for those devices, follow the steps below._ 
   * Open device tree source file for AD7380

           $ gedit arch/arm/boot/dts/socfpga_cyclone5_tei0022_02_axi_hdmi_ad7380.dts

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad738x/ad7380_dts_source.png" width="500" hspace="40"/>
<br>

   *  Modify the compatible string as shown below in file opened.

           For AD7383, modify the string highlighted below to "adi,ad7383" and save the file.
           For AD7386, modify the string highlighted below to "adi,ad7386" and save the file.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad738x/ad7380_dts_modification.png" width="500" hspace="40" />
<br><br>

_**NOTE:** Device tree source for AD7381 is compatible with AD7384, AD7387 and AD7388. To build for those devices, follow the steps below._ 
   * Open device tree source file for AD7381

           $ gedit arch/arm/boot/dts/socfpga_cyclone5_tei0022_02_axi_hdmi_ad7381.dts

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad738x/ad7381_dts_source.png" width="500" hspace="40"/>

   * Modify the compatible string as shown below.

           For AD7384, modify the string highlighted below to "adi,ad7384" and save the file.
           For AD7387, modify the string highlighted below to "adi,ad7387" and save the file.
           For AD7388, modify the string highlighted below to "adi,ad7388" and save the file.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad738x/ad7381_dts_modification.png" width="500" hspace="40"/>

<br><br>

***

**[Next - Update the SD Card (Linux)](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD738x-Platform-Build-Update-the-SD-Card)**
  
**[Return to Build the Example Design](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD738x-Platform-Build-the-Example-Design)**  
**[Return to AD738x Platform User Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD738x-Platform-User-Guide)**  
