1. Source the environment   

        $ source ~/gcc-linaro/gcc-linaro-5.5.0-2017.10-x86_64_arm-linux-gnueabi/env.sh  
  
2. Clone the git repo 

        $ cd ~/ad469x
        $ git clone https://github.com/ArrowElectronics/linux.git 
  
3. Change into the new repo  
  
        $ cd linux  

4. Check out the Altera 4.19 branch  
  
        $ git checkout altera_4.19 
  
5. Build the defconfig

        $ make socfpga_tei0022_adi_defconfig  
  
6. Build the kernel  
  
        $ make zImage  
  
7. Review the device tree source file

_**NOTE:** Device tree source for AD469x is compatible with both AD4695 and AD4696. The current DTS configuration builds automatically for AD4696 and hence no change is required. To build for AD4695 instead, follow the steps below._ 
   * Open device tree source file for AD469x

           $ gedit arch/arm/boot/dts/socfpga_cyclone5_tei0022_02_axi_hdmi_ad469x.dts

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad469x/ad4696_build_dts_open_file.png" width="500" hspace="40"/>
<br>

   *  Modify the compatible string as shown below in file opened.

           For AD4695, modify the string highlighted below to "adi,ad4695" and save the file.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad469x/ad4696_build_dts_open_file_marked.png" width="500" hspace="40" />
<br><br>

8. Build the device tree blob  

        $ make socfpga_cyclone5_tei0022_02_axi_hdmi_ad469x.dtb 

<br>

***

**[Next - Update the SD Card](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD469x-Platform-Build-Update-the-SD-Card)**
  
**[Return to Build the Example Design](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD469x-Platform-Build-the-Example-Design)**  
**[Return to AD469x Platform User Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD469x-Platform-User-Guide)**  
