The following section assumes that the reader has previously created a [Bootable SD Card Image](https://github.com/ArrowElectronics/data-storm-daq/wiki/Bootable-SD-Card-image) for the GSRD.

# Table of Contents
1. [Insert the SD card adapter](#insert-the-sd-card-adapter)
1. [Update the FPGA image on the SD card](#update-the-fpga-image-on-the-sd-card)
1. [Update the Linux kernel image on the SD card](#update-the-linux-kernel-image-on-the-sd-card)
1. [Update the devicetree file on the SD card](#update-the-devicetree-file-on-the-sd-card)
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

## Update the FPGA image on the SD card

### Convert the FPGA image file to the Raw Binary Format (RBF)

1. Open a Nios II Command Shell

        Open a shell (Ctrl+Alt+T)

        $ ~/intelFPGA_lite/20.1/nios2eds/nios2_command_shell.sh

1. Convert the FPGA image file to the RBF format

        $ cd ~/datastorm_daq/hdl/projects/arrow_ghrd/tei0022/partial_source/output_files

        $ quartus_cpf -c -o bitstream_compression=on system_top.sof soc_system.rbf

### Copy the RBF file to the SD card

        $ mkdir /media/soceds/BOOT/output_files 

        $ cp /home/soceds/datastorm_daq/hdl/projects/arrow_ghrd/tei0022/partial_source/output_files/soc_system.rbf /media/soceds/BOOT/output_files

## Update the Linux kernel image on the SD card

        $ cp /home/soceds/datastorm_daq/linux/arch/arm/boot/zImage /media/soceds/BOOT

## Update the devicetree file on the SD card


        $ mv /home/soceds/datastorm_daq/linux/arch/arm/boot/dts/socfpga_cyclone5_tei0022_arrow_ghrd.dtb /home/soceds/datastorm_daq/linux/arch/arm/boot/dts/soc_system.dtb 

        $ cp /home/soceds/datastorm_daq/linux/arch/arm/boot/dts/soc_system.dtb /media/soceds/BOOT

## Eject the SD card adapter

**Note : Never remove the SD card media from the Linux host before it has been ejected.** 

To Eject the media :

- Click on the eject button in the file manager partition named BOOT

<br><br>

**[Next - Power on and boot the Datastorm DAQ with FMC card](https://github.com/ArrowElectronics/data-storm-daq/wiki/power-on-and-boot-the-datastorm-daq-with-fmc-card)**

**[Return to - Modify the Linux Devicetree](Modify-the-Linux-Devicetree)**  
**[Return to - Add an FMC Card to the GSRD](https://github.com/ArrowElectronics/data-storm-daq/wiki/Add-an-FMC-Card-to-the-GSRD)**  
