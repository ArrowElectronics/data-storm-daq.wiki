In the previous section, methods are described to build the binary file of the no-OS project along with the custom u-boot script. In the following sections, methods are described to build the FPGA image and the Pre-loader and uboot images. These files must be copied to the SD card in order for the system to boot. The following steps describe how to implement this. The instructions below assume that a partitioned SD card is being used.

# Table of Contents

1. [Insert the SD card adapter](#insert-the-sd-card-adapter)
1. [Prepare and Install the SD Card](#prepare-and-install-the-sd-card)
1. [Copy the Preloader and uboot images to the SD card](#copy-the-preloader-and-uboot-images-to-the-sd-card)
1. [Copy the FPGA image to the SD card](#copy-the-fpga-image-to-the-sd-card)
1. [Copy the custom uboot script to the SD card](#copy-the-custom-uboot-script-to-the-sd-card)
1. [Copy the bootable binary file to the SD card](#copy-the-bootable-binary-file-to-the-sd-card)
1. [Copy the arguments JSON file to the SD card](#copy-the-arguments-JSON-file-to-the-sd-card)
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

1. Download the SD card image by clicking on the following hyperlink [tei0022_gsrd_20220310.tar.gz](https://datastormdaq.s3.us-east-2.amazonaws.com/tei0022_gsrd_20220310.tar.gz). Choose the option to __Save the File__. The file will be placed in the __Downloads__ folder. Allow a few minutes for the download to complete. 

1. Extract the SD card image from the binaries archive. 
  
        $ tar -xvzf ~/Downloads/tei0022_gsrd_20220310.tar.gz  -C ~/Downloads
  
1. Use _dd_ utility to write the SD image to the SD card. Use _soceds1_ as the password when prompted. Substitute the letter x with the actual drive letter discovered above.
  
        $ sudo dd if=~/Downloads/tei0022_gsrd_20220310.img of=/dev/sdx bs=1M status=progress

1. Use _sync_ utility to flush the changes to the SD card.  
  
        $ sudo sync  

## Copy the Preloader and uboot images to the SD card

 Exercise caution: dd targeted at an incorrect drive letter can brick your computer.

1. Use _dd_ utility to write the Preloader image to the SD card binary partition. Use _soceds1_ as the password when prompted.  
  
        $ sudo dd if=~/adrv9002/hdl/projects/adrv9002_fmc/tei0022/software/spl_bsp/preloader-mkpimage.bin of=/dev/sdx3 bs=64k seek=0		

1. Use _dd_ utility to write the uboot image to the SD card binary partition. Use _soceds1_ as the password when prompted.  
  
        $ sudo dd if=~/adrv9002/hdl/projects/adrv9002_fmc/tei0022/software/spl_bsp/uboot-socfpga/u-boot.img of=/dev/sdx3 bs=64k seek=4 

1. Use _sync_ utility to flush the changes to the SD card.  
  
        $ sudo sync  


## Copy the FPGA image to the SD card

### Convert the FPGA image file to the Raw Binary Format (RBF)

1. Open a Nios II Command Shell

        $ ~/intelFPGA_lite/20.1/nios2eds/nios2_command_shell.sh

1. Convert the FPGA image file to the RBF format

        $ cd ~/adrv9002/hdl/projects/adrv9002_fmc/tei0022

        $ quartus_cpf -c -o bitstream_compression=on adrv9001_tei0022.sof soc_system.rbf

### Copy the RBF file to the SD card

        $ mkdir /media/soceds/BOOT/output_files

        $ cp /home/soceds/adrv9002/hdl/projects/adrv9002_fmc/tei0022/soc_system.rbf /media/soceds/BOOT/output_files

## Copy the custom uboot script to the SD card

        $ cp /home/soceds/adrv9002/no-OS/projects/adrv9001/build/u-boot.scr /media/soceds/BOOT

## Copy the bootable binary file to the SD card

        $ cp /home/soceds/adrv9002/no-OS/projects/adrv9001/build/hwlib.bin /media/soceds/BOOT

## Copy the arguments JSON file to the SD card

        $ cp /home/soceds/adrv9002/no-OS/projects/adrv9001/argsConfig.json /media/soceds/BOOT

## Eject the SD card adapter

**Note : Never remove the SD card media from the Linux host before it has been ejected.** 

To Eject the media :

- Click on the eject button in the file manager partition named BOOT

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/gsrd_files/eject.png" width="200" hspace="40"/>

<br><br>
  
*** 

**[Run the Demonstration Standalone](https://github.com/ArrowElectronics/data-storm-daq/wiki/Run-the-ADRV9002-Demonstration-Standalone)**   
**[Run the Demonstration via Ethernet](https://github.com/ArrowElectronics/data-storm-daq/wiki/Run-the-ADRV9002-Demonstration-via-Ethernet)**

**[Return to Build the Example Design](https://github.com/ArrowElectronics/data-storm-daq/wiki/adrv9002-Platform-Build-the-Example-Design)**  
**[Return to adrv9002 Platform User Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/adrv9002-Platform-User-Guide)**  
