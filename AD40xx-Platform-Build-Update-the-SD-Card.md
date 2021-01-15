In the previous sections methods are described to build the FPGA image, the Linux kernel, the Linux devicetree and finally the Preloader and uboot images. These files must be copied to the SD card in order for the system to boot. The following steps describe how to implement this. The instructions below assume that a partitioned SD card is being used. The easiest way to achieve this is to copy the complete SD card image as described [here](https://github.com/ArrowElectronics/data-storm-daq/wiki/Prepare-and-Install-the-SD-Card-(AD40xx)).

# Table of Contents

1. [Copy the Preloader and uboot images to the SD card](#copy-the-preloader-and-uboot-images-to-the-sd-card)
2. [Copy the FPGA image to the SD card](#copy-the-fpga-image-to-the-sd-card)
3. [Copy the Linux kernel image to the SD card](#copy-the-linux-kernel-image-to-the-sd-card)
4. [Copy the devicetree file to the SD card](#copy-the-devicetree-file-to-the-sd-card)

__Note : Wherever references below are made to "inserting the SD card" this can can be interpreted as the following.__

- Insert the Micro SD Card into the USB to Micro SD card Adapter. 
- Plug the USB Adapter into the host PC. 
- Connect the USB Adapter to the Virtual Machine.   

        Player --> Removable Devices --> <Brand name of USB Adapter> Connect (Disconnect from host)

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/disconnect_from_host.png" width="800" hspace="40"/>

__Note : For reference purposes, the FAT partition will appear in the File Manager as a partition called BOOT__

## Copy the Preloader and uboot images to the SD card

 Exercise caution: dd targeted at an incorrect drive letter can brick your computer.

1. Open a shell (Ctrl+Alt+T)

1. Determine the device associated with the SD card on the host. Run the command below before and after inserting the SD card. The new drive letter will show up as _/dev/sdx/_ where 'x' represents the actual letter (a,b,c,d etc)  
  
        $ cat /proc/partitions

1. Use _dd_ utility to write the Preloader image to the SD card binary partition. Use _soceds1_ as the password when prompted.  
  
        $ sudo dd if=~/ad40xx/hdl/projects/ad40xx_fmc/tei0022/software/spl_bsp/preloader-mkpimage.bin of=/dev/sdx3 bs=64k seek=0		

1. Use _dd_ utility to write the uboot image to the SD card binary partition. Use _soceds1_ as the password when prompted.  
  
        $ sudo dd if=~/ad40xx/hdl/projects/ad40xx_fmc/tei0022/software/spl_bsp/uboot-socfpga/u-boot.img of=/dev/sdx3 bs=64k seek=4 

1. Use _sync_ utility to flush the changes to the SD card.  
  
        $ sudo sync  

1. Eject the mounted drive before removing the SD card media. 

## Copy the FPGA image to the SD card

### Convert the FPGA image file to the Raw Binary Format (RBF)

1. Open a Nios II Command Shell

        Open a shell (Ctrl+Alt+T)

        $ ~/intelFPGA_lite/20.1/nios2eds/nios2_command_shell.sh

1. Convert the FPGA image file to the RBF format

        $ cd ~/ad40xx/hdl/projects/ad40xx_fmc/tei0022

        $ quartus_cpf -c -o bitstream_compression=on ad40xx_fmc_tei0022_timing.sof soc_system.rbf

### Copy the RBF file to the SD card

1. Insert the SD card into the host computer

1. Open a File browser. Create an output_files folder in the SD card FAT partition in the browser and then navigate to it.

1. Open a second File browser. Navigate to the FPGA image folder __/home/soceds/ad40xx/hdl/projects/ad40xx_fmc/tei0022__

1. Drop and drag the __soc_system.rbf__ file into the __output_files__ folder of the FAT partition of the SD card. 

1. Eject the mounted drive before removing the SD card media if using a Linux host.

## Copy the Linux kernel image to the SD card

Note: This must be done on a Linux host.

1. Insert the SD card into the host computer

1. Open a File browser. Navigate to the SD card FAT partition in the browser.

1. Open a second File browser. Navigate to the kernel image folder located at __/home/soceds/ad40xx/linux/arch/arm/boot__

1. Drop and drag the __zImage__ file to the FAT partition of the SD card.

1. Eject the mounted drive before removing the SD card media.

## Copy the devicetree file to the SD card

Note: This must be done on a Linux host.

1. Insert the SD card into the host computer

1. Open a File browser. Navigate to the SD card FAT partition in the browser.

1. Open a second File browser. Navigate to the devicetree image folder located at __/home/soceds/ad40xx/linux/arch/arm/boot/dts__

1. Rename the file **socfpga_cyclone5_tei0022_02_axi_hdmi_ad4020.dtb** to **soc_system.dtb**

1. Drop and drag the **soc_system.dtb** file to the FAT partition of the SD card.

1. Eject the mounted drive before removing the SD card media.

<br><br>
  
***  

**[Return - Build the Example Design](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD40xx-Platform-Build-the-Example-Design)**  
**[Return - AD40xx Platform User Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD40xx-Platform-User-Guide)**  
