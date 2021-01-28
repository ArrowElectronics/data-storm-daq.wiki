The following section assumes that the reader has previously created a [Bootable SD Card Image](https://github.com/ArrowElectronics/data-storm-daq/wiki/Bootable-SD-Card-image) for the GSRD.

__Note : Wherever references below are made to "inserting the SD card" this can can be interpreted as the following.__

- Insert the Micro SD Card into the USB to Micro SD card Adapter. 
- Plug the USB Adapter into the host PC. 
- Connect the USB Adapter to the Virtual Machine.   

        Player --> Removable Devices --> <Brand name of USB Adapter> Connect (Disconnect from host)

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/disconnect_from_host.png" width="800" hspace="40"/>

## Update the SD Card Image

# Table of Contents
1. [Insert the SD card adapter](#insert-the-sd-card-adapter)
1. [Update the FPGA image on the SD card](#update-the-fpga-image-on-the-sd-card)
2. [Update the Linux kernel image on the SD card](#update-the-linux-kernel-image-on-the-sd-card)
3. [Update the devicetree file on the SD card](#update-the-devicetree-file-on-the-sd-card)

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

1. Insert the SD card into the host computer

1. Open a File browser. Create an output_files folder in the SD card FAT partition in the browser and then navigate to it.

1. Open a second File browser. Navigate to the FPGA image folder __/home/soceds/datastorm_daq/hdl/projects/arrow_ghrd/tei0022/partial_source/output_files__

1. Drop and drag the __soc_system.rbf__ file into the __output_files__ folder of the FAT partition of the SD card. 

1. Eject the mounted drive before removing the SD card media if using a Linux host.

## Update the Linux kernel image on the SD card

1. Insert the SD card into the host computer

1. Open a File browser. Navigate to the SD card FAT partition in the browser.

1. Open a second File browser. Navigate to the kernel image folder located at __/home/soceds/datastorm_daq/linux/arch/arm/boot__

1. Drop and drag the __zImage__ file to the FAT partition of the SD card.

1. Eject the mounted drive before removing the SD card media.

## Update the devicetree file on the SD card

1. Insert the SD card into the host computer

1. Open a File browser. Navigate to the SD card FAT partition in the browser.

1. Open a second File browser. Navigate to the devicetree image folder located at __/home/soceds/datastorm_daq/linux/arch/arm/boot/dts__

1. Rename the file **socfpga_cyclone5_tei0022_arrow_ghrd.dtb** to **soc_system.dtb**

1. Drop and drag the **soc_system.dtb** file to the FAT partition of the SD card.

1. Eject the mounted drive before removing the SD card media.

<br><br>

**[Back to FMC Card Reference Design](https://github.com/ArrowElectronics/data-storm-daq/wiki/FMC-Card-Reference-Design)**  
**[Back to Developer Resources](https://github.com/ArrowElectronics/data-storm-daq/wiki#developer-resources)**