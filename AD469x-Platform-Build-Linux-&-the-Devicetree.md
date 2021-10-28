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
  
7. Build the device tree blob  

        $ make socfpga_cyclone5_tei0022_02_axi_hdmi_ad469x.dtb 

<br><br>

***

**[Next - Update the SD Card](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD469x-Platform-Build-Update-the-SD-Card)**
  
**[Return to Build the Example Design](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD469x-Platform-Build-the-Example-Design)**  
**[Return to AD469x Platform User Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD469x-Platform-User-Guide)**  
