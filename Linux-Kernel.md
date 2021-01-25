The Linux® kernel is the main component of a Linux operating system (OS) and is the core interface between a computer's hardware and its processes. It communicates between the two, managing resources as efficiently as possible. This page will instruct the user how to configure the Kernel for the GSRD and how to compile it.

Useful reference material for the Linux Kernel can be found here
* [README](https://github.com/ArrowElectronics/linux/blob/altera_4.14/Documentation/admin-guide/README.rst)
* [Linux Kernel Documentation](https://www.kernel.org/doc/html/latest/)

## Build with Kernel

1. Open a shell (Ctrl+Alt+T)
  
1. Source the environment   

        $ source ~/gcc-linaro/gcc-linaro-5.5.0-2017.10-x86_64_arm-linux-gnueabi/env.sh  
  
1. Clone the git repo 

        $ cd /home/soceds/datastorm_daq

        $ git clone https://github.com/ArrowElectronics/linux.git 
  
1. Change into the new repo  
  
        $ cd linux  

1. Check out the Altera 4.19 branch  
  
        $ git checkout altera_4.19 
  
1. Edit __/home/soceds/datastorm_daq/linux/arch/arm/configs/socfpga_tei0022_arrow_ghrd_defconfig__

        $ gedit /home/soceds/datastorm_daq/linux/arch/arm/configs/socfpga_tei0022_arrow_ghrd_defconfig &

1. Add the following lines to add driver support for the ADV7511 HDMI PHY and the DRM graphics infrastructure

    - CONFIG_HAS_IOMEM=y
    - CONFIG_DRM=y
    - CONFIG_DRM_BRIDGE=y 
    - CONFIG_DRM_I2C_ADV7511=y

1. Add the following line to add a driver to support the Analog Devices axi_hdmi controller

    - CONFIG_DRM_ADI_AXI_HDMI=y

1. Add the following lines to add drivers for contiguous memory allocation for the video frame buffer

    - CONFIG_CMA=y
    - CONFIG_DMA_CMA=y
    - CONFIG_CMA_SIZE_MBYTES=128

1. Save socfpga_tei0022_arrow_ghrd_defconfig
 
1. Set the defconfig

        $ make socfpga_tei0022_arrow_ghrd_defconfig 
  
1. Build the kernel  
  
        $ make zImage  
  

<br>

**[Next - Build Linux Devicetree](https://github.com/ArrowElectronics/data-storm-daq/wiki/Linux-Devicetree)**

**[Return - GSRD](https://github.com/ArrowElectronics/data-storm-daq/wiki/Golden-System-Reference-Design-(GSRD))**

