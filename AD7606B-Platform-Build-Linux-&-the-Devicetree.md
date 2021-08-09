1. Source the environment   

        $ source ~/gcc-linaro/gcc-linaro-5.5.0-2017.10-x86_64_arm-linux-gnueabi/env.sh  
  
2. Clone the git repo 

        $ cd ~/ad7606b
        $ git clone https://github.com/ArrowElectronics/linux.git 
  
3. Change into the new repo  
  
        $ cd linux  

4. Check out the Altera 4.19 branch  
  
        $ git checkout altera_4.19 
  
5. Edit the defconfig to build either serial or parallel interface drivers

        $ vi linux/arch/arm/config/socfpga_tei0022_adi_defconfig

* Uncomment CONFIG_AD7606_IFACE_SPI=y as shown below to build for AD7606B Serial Interface drivers

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad7606b/linux_serialbuild_ad7606b.png" width="500" hspace="50" /> 

<br>

* Uncomment CONFIG_AD7606_IFACE_PARALLEL=y as shown below to build for AD7606B Parallel Interface drivers

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad7606b/linux_parallelbuild_ad7606b.png" width="500" hspace="50" /> 

5. Build the defconfig

        $ make socfpga_tei0022_adi_defconfig  
  
6. Build the kernel  
  
        $ make zImage  
  
7. Build the device tree blob  

        $ make socfpga_cyclone5_tei0022_02_axi_hdmi_ad7606b.dtb 

<br><br>

***

**[Next - Update the SD Card](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7606B-Platform-Build-Update-the-SD-Card)**
  
**[Return to Build the Example Design](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7606B-Platform-Build-the-Example-Design)**  
**[Return to AD7606B Platform User Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7606B-Platform-User-Guide)**  
