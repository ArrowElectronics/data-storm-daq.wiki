The Cyclone V SoC FPGA has three sources that the ARM processor can boot from.

* SD Card
* NAND flash
* QSPI (NOR) flash

The DataStorm DAQ provides the SD Card and QSPI flash options. The GSRD provided boots from the SD Card. This card is divided into three partitions (FAT32, EXT Linux, Binary). The Preloader and U-Boot are written to the binary partition. The FPGA Raw Binary File (RBF) image, the Linux Kernel and the Linux devicetree are written to the FAT32 partition, and the Linux Root Filesystem is written to the EXT Linux partition. 

The user is provided with an SD card image that has the three partitions, with the Linux Root Filesystem installed in the Linux EXT4 partition. This image is not bootable in its downloaded state. The FAT partition and the Binary partition are not populated. The instructions below show how to obtain that image and also add the <b>remainder</b> of the SD card contents in the unpopulated partitions. The user must add the additional SD card contents for it to be fully bootable.

## Compile the SD Card Image

# Table of Contents
1. [Prepare and Install the SD Card](#prepare-and-install-the-sd)
2. [Copy the Preloader and uboot images to the SD card](#copy-the-preloader-and-uboot-images-to-the-sd-card)
3. [Copy the FPGA image to the SD card](#copy-the-fpga-image-to-the-sd-card)
4. [Copy the Linux kernel image to the SD card](#copy-the-linux-kernel-image-to-the-sd-card)
5. [Copy the devicetree file to the SD card](#copy-the-devicetree-file-to-the-sd-card)

## Prepare and Install the SD Card

This can be done with a Linux or Windows host.   

### Copy the root filesystem to the SD card using a Linux host

 ***Exercise caution: _dd_ targeted at an incorrect drive letter can brick your computer!***

1. Download the SD card image [tei0022_gsrd_20200910.tar.gz](https://s3.amazonaws.com/arrow_sjk/tei0022_gsrd_20200910.tar.gz)

2. Extract the SD card image from the binaries archive.  
  
        $ tar -xvzf tei0022_gsrd_20200910.tar.gz  
  

3. Determine the device associated with the SD card on the host. Run the command below before and after inserting the SD card. The new drive letter will show up as _/dev/sdx/_ where ___x___ represents the actual letter (_a,b,c,d_ etc)  
  
        $ cat /proc/partitions  
 
4. Use _dd_ utility to write the SD image to the SD card. Use _soceds1_ as the password when prompted.  
  
        $ sudo dd if=tei0022_gsrd_20200910.img of=/dev/sdx bs=512  

5. Use _sync_ utility to flush the changes to the SD card.  
  
        $ sudo sync  

6. Eject the mounted drive before removing the SD card media.

### Copy the root filesystem to the SD card using a Windows host
1. Download the SD card image [tei0022_gsrd_20200910.tar.gz](https://s3.amazonaws.com/arrow_sjk/tei0022_gsrd_20200910.tar.gz)

2. Extract the SD card image from the binaries archive using a _BASH_ shell  
  
        $ tar -xvzf tei0022_gsrd_20200910.tar.gz  

3. Get disk imaging software [Win32diskimager](http://sourceforge.net/projects/win32diskimager)

4. Insert the SD Adaptor. Use Windows Explorer to determine the drive letter

5. Select the ___Image File___. Navigate to _tei0022_gsrd_20200910_

6. Press the ___Write___ button

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/win32diskimager.jpg" hspace="40"/>

## Copy the Preloader and uboot images to the SD card

 Note: This must be done on a Linux host.

 Exercise caution: dd targeted at an incorrect drive letter can brick your computer.

1. Determine the device associated with the SD card on the host. Run the command below before and after inserting the SD card. The new drive letter will show up as _/dev/sdx/_ where 'x' represents the actual letter (a,b,c,d etc)  
  
        $ cat /proc/partitions

2. Navigate to the Preloader image folder

        $ cd <hdl-repo-directory>/hdl/projects/arrow_ghrd/tei0022/software/spl_bsp	

3. Use _dd_ utility to write the Preloader image to the SD card binary partition. Use _soceds1_ as the password when prompted.  
  
        $ sudo dd if=preloader-mkpimage.bin of=/dev/sdx3 bs=64k seek=0		

4. Navigate to the uboot image folder

        $ cd <hdl-repo-directory>/hdl/projects/arrow_ghrd/tei0022/software/spl_bsp/uboot-socfpga
 
5. Use _dd_ utility to write the uboot image to the SD card binary partition. Use _soceds1_ as the password when prompted.  
  
        $ sudo dd if=u-boot.img of=/dev/sdx3 bs=64k seek=4 

6. Use _sync_ utility to flush the changes to the SD card.  
  
        $ sudo sync  

7. Eject the mounted drive before removing the SD card media. 

## Copy the FPGA image to the SD card

### Convert the FPGA image file to the Raw Binary Format (RBF)

1. Open a Nios II Embedded Command Shell

2. Navigate to the FPGA image folder

        $ cd <hdl-repo-directory>/hdl/projects/arrow_ghrd/tei0022/output_files

3. Convert the FPGA image file to the RBF format

        $ quartus_cpf -c -o bitstream_compression=on system_top.sof soc_system.rbf

### Copy the RBF file to the SD card

 Note: This can be done on a Linux or Windows host 

1. Insert the SD card into the host computer

2. Open a File browser such as 'Files' in Ubuntu or 'Windows Explorer' in Windows. Create an output_files folder in the SD card FAT partition in the browser and then navigate to it.

3. Open a second File browser. Navigate to the FPGA image folder

        $ cd <hdl-repo-directory>/hdl/projects/arrow_ghrd/tei0022/output_files

4. Drop and drag the __soc_system.rbf__ file into the __output_files__ folder of the FAT partition of the SD card. 

5. Eject the mounted drive before removing the SD card media if using a Linux host.

## Copy the Linux kernel image to the SD card

Note: This can be done on a Linux or Windows host

1. Insert the SD card into the host computer

2. Open a File browser such as 'Files' in Ubuntu or 'Windows Explorer' in Windows. Navigate to the SD card FAT partition in the browser.

3. Open a second File browser. Navigate to the kernel image folder located at &lt;linux-repo-directory&gt;/linux/arch/arm/boot

4. Drop and drag the __zImage__ file to the FAT partition of the SD card.

5. Eject the mounted drive before removing the SD card media.

## Copy the devicetree file to the SD card

Note: This can be done on a Linux or Windows host

1. Insert the SD card into the host computer

2. Open a File browser such as 'Files' in Ubuntu or 'Windows Explorer' in Windows. Navigate to the SD card FAT partition in the browser.

3. Open a second File browser. Navigate to the devicetree image folder located at &lt;linux-repo-directory&gt;/linux/arch/arm/boot/dts

4. Rename the file **socfpga_cyclone5_tei0022_arrow_ghrd.dtb** to **soc_system.dtb**

4. Drop and drag the **soc_system.dtb** file to the FAT partition of the SD card.

5. Eject the mounted drive before removing the SD card media.

<br><br>

**[Return - GSRD](https://github.com/ArrowElectronics/data-storm-daq/wiki/Golden-System-Reference-Design-(GSRD))**


