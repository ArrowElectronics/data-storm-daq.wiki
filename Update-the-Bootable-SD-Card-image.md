The following section assumes that the reader has previously created a [Bootable SD Card Image](https://github.com/ArrowElectronics/data-storm-daq/wiki/Bootable-SD-Card-image) for the GSRD.

## Update the SD Card Image

# Table of Contents
1. [Update the FPGA image on the SD card](#update-the-fpga-image-on-the-sd-card)
2. [Update the Linux kernel image on the SD card](#update-the-linux-kernel-image-on-the-sd-card)
3. [Update the devicetree file on the SD card](#update-the-devicetree-file-on-the-sd-card)



## Update the FPGA image on the SD card

### Convert the FPGA image file to the Raw Binary Format (RBF)

1. Open a Nios II Embedded Command Shell


        $ ./intelFPGA/18.0/embedded/embedded_command_shell.sh  

2. Navigate to the FPGA image folder

        $ Ex: cd <hdl-repo-directory>/hdl/projects/arrow_ghrd/tei0022/output_files

3. Convert the FPGA image file to the RBF format

        $ quartus_cpf -c -o bitstream_compression=on <project-name>.sof soc_system.rbf

### Copy the RBF file to the SD card

 Note: This can be done on a Linux or Windows host 

1. Insert the SD card into the host computer

2. Open a File browser such as 'Files' in Ubuntu or 'Windows Explorer' in Windows. Navigate to the output_files folder in the SD card FAT partition in the browser.

3. Open a second File browser. Navigate to the FPGA image folder

        $ cd <hdl-repo-directory>/hdl/projects/arrow_ghrd/tei0022

4. Drop and drag the soc_system.rbf file into the output_files folder of the FAT partition of the SD card. 

5. Eject the mounted drive before removing the SD card media if using a Linux host.

## Update the Linux kernel image on the SD card

Note: This must be done on a Linux host.

1. Insert the SD card into the host computer

2. Open a File browser such as 'Files' in Ubuntu. Navigate to the SD card FAT partition in the browser.

3. Open a second File browser. Navigate to the kernel image folder located at &lt;linux-repo-directory&gt;/linux/arch/arm/boot

4. Drop and drag the zImage file to the FAT partition of the SD card.

5. Eject the mounted drive before removing the SD card media.

## Update the devicetree file on the SD card

Note: This must be done on a Linux host.

1. Insert the SD card into the host computer

2. Open a File browser such as 'Files' in Ubuntu. Navigate to the SD card FAT partition in the browser.

3. Open a second File browser. Navigate to the devicetree image folder located at &lt;linux-repo-directory&gt;/linux/arch/arm/boot/dts

4. Rename the file **socfpga_cyclone5_tei0022_arrow_ghrd.dtb** to **soc_system.dtb**

4. Drop and drag the soc_system.dtb file to the FAT partition of the SD card.

5. Eject the mounted drive before removing the SD card media.

<br><br>

**[Back to FMC Card Reference Design](https://github.com/ArrowElectronics/data-storm-daq/wiki/FMC-Card-Reference-Design)**  
**[Back to Developer Resources](https://github.com/ArrowElectronics/data-storm-daq/wiki#developer-resources)**