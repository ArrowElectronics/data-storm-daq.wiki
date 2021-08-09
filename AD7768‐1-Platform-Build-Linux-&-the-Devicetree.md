1. Source the environment   

        $ source ~/gcc-linaro/gcc-linaro-5.5.0-2017.10-x86_64_arm-linux-gnueabi/env.sh  
  
2. Clone the git repo 

        $ cd ~/ad7768-1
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

        $ make socfpga_cyclone5_tei0022_03_axi_hdmi_ad7768-1.dtb 

<br><br>

***

**[Next - Update the SD Card (Linux)](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7768%E2%80%901-Platform-Build-Update-the-SD-Card)**
  
**[Return to Build the Example Design](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7768‐1-Platform-Build-the-Example-Design)**  
**[Return to AD7768-1 Platform User Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7768‐1-Platform-User-Guide)**  
