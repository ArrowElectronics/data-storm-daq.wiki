In the previous sections methods are described to build the FPGA image, the Linux kernel, the Linux devicetree and finally the Preloader and uboot images. These files must be copied to the SD card in order for the system to boot. The following steps describe how to implement this. The instructions below assume that a partitioned SD card is being used. The easiest way to achieve this is to copy the complete SD card image as described [here](https://github.com/ArrowElectronics/data-storm-daq/wiki/Prepare-and-Install-the-SD-Card-(AD40xx)).

# Table of Contents

1. [Insert the SD card adapter](#insert-the-sd-card-adapter)
1. [Prepare and Install the SD Card](#prepare-and-install-the-sd)
1. [Copy the Preloader and uboot images to the SD card](#copy-the-preloader-and-uboot-images-to-the-sd-card)
1. [Copy the FPGA image to the SD card](#copy-the-fpga-image-to-the-sd-card)
1. [Copy the Linux kernel image to the SD card](#copy-the-linux-kernel-image-to-the-sd-card)
1. [Copy the devicetree file to the SD card](#copy-the-devicetree-file-to-the-sd-card)
1. [Eject the SD card adapter](#eject-the-sd-card-adapter)

## Insert the SD card adapter

Determine the device associated with the SD card on the host. Run the command below **before and after** inserting the SD card. The new drive letter will show up as _/dev/sdx/_ where ___x___ represents the actual letter (_a,b,c,d_ etc). Substitute the letter x with the actual letter in the dd commands listed below. 
  
        $ cat /proc/partitions

- Insert the Micro SD Card into the USB to Micro SD card Adapter. 
- Plug the USB Adapter into the host PC. 
- The VM will detect the Adapter and ask the user to choose where it should be connected   

        Choose "Connect to a virtual machine" and select OK

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/gsrd_files/usb_drive_connect.png" width="400" hspace="40"/>

Two file manager windows will open in the VM. The first called BOOT represents the FAT partition. The second called rootfs represents the Linux root file system partition. Close this partition (by clicking on the 'X' in the top left part of the window) since it will not be utilized

## Prepare and Install the SD Card

### Copy the root filesystem to the SD card

 ***Exercise caution: _dd_ targeted at an incorrect drive letter can brick your computer!***

1. Open a shell (Ctrl+Alt+T)

1. Download the SD card image by clicking on the following hyperlink [tei0022_gsrd_20200910.tar.gz](https://s3.amazonaws.com/arrow_sjk/tei0022_gsrd_20200910.tar.gz). Choose the option to __Save the File__. The file will be placed in the __Downloads__ folder. Allow a few minutes for the download to complete. 

1. Extract the SD card image from the binaries archive. 
  
        $ tar -xvzf ~/Downloads/tei0022_gsrd_20200910.tar.gz  -C ~/Downloads
  
1. Use _dd_ utility to write the SD image to the SD card. Use _soceds1_ as the password when prompted. Substitute the letter x with the actual drive letter discovered above.
  
        $ sudo dd if=~/Downloads/tei0022_gsrd_20200910.img of=/dev/sdx bs=1M status=progress

1. Use _sync_ utility to flush the changes to the SD card.  
  
        $ sudo sync  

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


## Copy the Linux kernel image to the SD card

Note: This must be done on a Linux host.

1. Insert the SD card into the host computer

1. Open a File browser. Navigate to the SD card FAT partition in the browser.

1. Open a second File browser. Navigate to the kernel image folder located at __/home/soceds/ad40xx/linux/arch/arm/boot__

1. Drop and drag the __zImage__ file to the FAT partition of the SD card.


## Copy the devicetree file to the SD card

Note: This must be done on a Linux host.

1. Insert the SD card into the host computer

1. Open a File browser. Navigate to the SD card FAT partition in the browser.

1. Open a second File browser. Navigate to the devicetree image folder located at __/home/soceds/ad40xx/linux/arch/arm/boot/dts__

1. Rename the file **socfpga_cyclone5_tei0022_02_axi_hdmi_ad4020.dtb** to **soc_system.dtb**

1. Drop and drag the **soc_system.dtb** file to the FAT partition of the SD card.

<br><br>
  
***  

**[Return - Build the Example Design](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD40xx-Platform-Build-the-Example-Design)**  
**[Return - AD40xx Platform User Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD40xx-Platform-User-Guide)**  
