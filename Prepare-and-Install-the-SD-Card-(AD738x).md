This can be done with a Windows host. Follow the instructions included in the case in which your kit was shipped to determine whether this step is required. Or check the contents of the SD card on your host file system.  If you don't see the image already installed, then proceed with the instructions below.  


### Copy the bootable image to the SD card using a Windows host

1. Download the SD card image as per one of below desired ADC from AD738x family: \
For using AD7380 ADC [ad738x_tei0022_03_adi_hdmi_20210831_serial.tar.gz](https://arrowelectronics-my.sharepoint.com/personal/shweta_potekar_einfochips_com/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fshweta%5Fpotekar%5Feinfochips%5Fcom%2FDocuments%2FMachine%5FBackup%2FProjects%2FADI%20DataStorm%2FADI%20DataStormDAQ%5FMilestone%2FM3%2FLinux%20Images) <br>
_**or**_
<br>For using AD7381 ADC [ad738x_tei0022_03_adi_hdmi_20210831_serial.tar.gz]()
                                                     
                                                         

1. Extract the SD card image from the binaries archive using [7-Zip  ](https://www.7-zip.org/download.html)
  
 `Since the file is a tar.gz, two passes of 7-Zip will be required to extract the SD card image file.` 

1. Get disk imaging software [Win32diskimager](http://sourceforge.net/projects/win32diskimager)

4. Insert the SD Adaptor. Use Windows Explorer to determine the drive letter

1. Select the appropriate ___Image File___ as per desired interface used. 
Navigate to ad738x_tei0022_03_adi_hdmi_20210831_serial.tar.gz using serial interface. 


1. Press the ___Write___ button

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/win32diskimager.jpg" hspace="40"/>

### Modify the SD card image to boot Linux or no-OS

The SD card can boot into a no-OS application or the Linux operating system. This is done by providing selectable u-boot script files on the SD card. 

Open the SD card file system in Windows explorer.

#### Linux bootable SD card image

       make a copy of the u-boot-linux file and rename it u-boot

#### no-OS bootable SD card image

       make a copy of the u-boot-no-os file and rename it u-boot


   _Note: SD card image for AD7380 is compatible and can be used for AD7383 & AD7386 but IIOscope will show device name as AD7380._<br>
   _Note: SD card image for AD7381 is compatible and can be used for AD7384 & AD7387 but IIOscope will show device name as AD7381._


<br><br>

***

__[Return to AD738x Quick Start Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD738x-Platform-Quick-Start-Guide)__ \
__[Next - Run the Demonstration Standalone](https://github.com/ArrowElectronics/data-storm-daq/wiki/Run-the-Demonstration-Standalone-(AD738x))__  \
__[Next - Run the Demonstration Remotely via Ethernet](https://github.com/ArrowElectronics/data-storm-daq/wiki/Run-the-Demonstration-Remotely-via-Ethernet-(AD738x))__ \
__[Next- Run the Demonstration Standalone no-OS](https://github.com/ArrowElectronics/data-storm-daq/wiki/Run-the-no-OS-Demonstration-Standalone-(AD738x))__
<br>

