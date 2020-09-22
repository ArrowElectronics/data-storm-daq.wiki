The Linux® kernel is the main component of a Linux operating system (OS) and is the core interface between a computer's hardware and its processes. It communicates between the 2, managing resources as efficiently as possible. This page will instruct the user how to configure the Kernel for the GSRD and how to compile it.

Useful reference material for the Linux Kernel can be found here
* [README](https://github.com/ArrowElectronics/linux/blob/altera_4.14/Documentation/admin-guide/README.rst)
* [Linux Kernel Documentation](https://www.kernel.org/doc/html/latest/)

# Table of Contents

1. [Build with provided Virtual Machine](#build-with-provided-virtual-machine)
2. [Build with user Linux Host](#build-with-user-linux-host) 

## Build with provided Virtual Machine  
1. Source the environment   

        $ source ~/gcc-linaro/gcc-linaro-5.5.0-2017.10-x86_64_arm-linux-gnueabi/env.sh  
  
2. Clone the git repo  

        $ git clone https://github.com/ArrowElectronics/linux.git 
  
3. Change into the new repo  
  
        $ cd linux  

4. Check out the Altera 4.19 branch  
  
        $ git checkout altera_4.19 
  
5. Edit /linux/arch/arm/configs/socfpga_tei0022_arrow_ghrd_defconfig

6. Add the following lines to add driver support for the ADV7511 HDMI PHY and the DRM graphics infrastructure

    - CONFIG_HAS_IOMEM=y
    - CONFIG_DRM=y
    - CONFIG_DRM_BRIDGE=y 
    - CONFIG_DRM_I2C_ADV7511=y

7. Add the following line to add a driver to support the Analog Devices axi_hdmi controller

    - CONFIG_DRM_ADI_AXI_HDMI=y

8. Add the following lines to add drivers for contiguous memory allocation for the video frame buffer

    - CONFIG_CMA=y
    - CONFIG_DMA_CMA=y
    - CONFIG_CMA_SIZE_MBYTES=128

9. Save /linux/arch/arm/configs/socfpga_tei0022_arrow_ghrd_defconfig
 
10. Set the defconfig

        $ make socfpga_tei0022_arrow_ghrd_defconfig 
  
11. Build the kernel  
  
        $ make zImage  
  

## Build with user Linux Host  
### a - Setting up the tool chain  
  
1. Download the [Linaro toolchain](https://releases.linaro.org/components/toolchain/binaries/latest-5/arm-linux-gnueabi/gcc-linaro-5.5.0-2017.10-x86_64_arm-linux-gnueabi.tar.xz)  
  

2. Create a directory where the toolchain will be extracted  
  
        $ mkdir ~/gcc-linaro  

3. Change into the new directory  

        $ cd ~/gcc-linaro  

4. Extract the toolchain  

        $ tar xzf ~/Downloads/gcc-linaro-5.5.0-2017.10-x86_64_arm-linux-gnueabi.tar.xz  
  
5. Create a simple script in your favorite text editor to setup the build in environment.  
Call it _env.sh_ in _~/gcc-linaro/gcc-linaro-5.5.0-2017.10-x86_64_arm-linux-gnueabi_  
  
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/build_env_script.PNG" width="700" />
  
<br><br>
### b - Building the Kernel and Device Tree  
  

1. Source the environment  

        $ source ~/gcc-linaro/gcc-linaro-5.5.0-2017.10-x86_64_arm-linux-gnueabi/env.sh  
  
2. Clone the git repo  

        $ git clone https://github.com/ArrowElectronics/linux.git 
  
3. Change into the new repo  
  
        $ cd linux  

4. Check out the Altera 4.19 branch  
  
        $ git checkout altera_4.19  
  
5. Edit /linux/arch/arm/configs/socfpga_tei0022_arrow_ghrd_defconfig

6. Add the following lines to add driver support for the ADV7511 HDMI PHY and the DRM graphics infrastructure

    - CONFIG_HAS_IOMEM=y
    - CONFIG_DRM=y
    - CONFIG_DRM_BRIDGE=y 
    - CONFIG_DRM_I2C_ADV7511=y

7. Add the following line to add a driver to support the Analog Devices axi_hdmi controller

    - CONFIG_DRM_ADI_AXI_HDMI=y

8. Add the following lines to add drivers for contiguous memory allocation for the video frame buffer

    - CONFIG_CMA=y
    - CONFIG_DMA_CMA=y
    - CONFIG_CMA_SIZE_MBYTES=128

9. Save /linux/arch/arm/configs/socfpga_tei0022_arrow_ghrd_defconfig
 
10. Set the defconfig

        $ make socfpga_tei0022_arrow_ghrd_defconfig 
  
11. Build the kernel  
  
        $ make zImage

<br>

**[Next - Build Linux Devicetree](https://github.com/ArrowElectronics/data-storm-daq/wiki/Linux-Devicetree)**

**[Return - GSRD](https://github.com/ArrowElectronics/data-storm-daq/wiki/Golden-System-Reference-Design-(GSRD))**

