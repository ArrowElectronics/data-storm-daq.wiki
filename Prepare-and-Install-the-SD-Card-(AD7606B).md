This can be done with a Windows host. Follow the instructions included in the case in which your kit was shipped to determine whether this step is required. Or check the contents of the SD card on your host file system.  If you don't see the image already installed, then proceed with the instructions below.  


### Copy the bootable image to the SD card using a Windows host

1. Download the SD card image as per one of below desired interface: \
For using AD7606B serial interface [ad7606b_tei0022_02_adi_hdmi_20210813_serial.tar.gz](https://arrowelectronics-my.sharepoint.com/:u:/r/personal/shweta_potekar_einfochips_com/Documents/Machine_Backup/Projects/ADI%20DataStorm/ADI%20DataStormDAQ_Milestone/M2/Linux%20images/ad7606b_tei0022_02_adi_hdmi_20210813_serial.tar.gz?csf=1&web=1&e=X7IgYi) \
                                                          _**or**_ \
For using AD7606B parallel interface [ad7606b_tei0022_02_adi_hdmi_20210813_parallel.tar.gz](https://arrowelectronics-my.sharepoint.com/personal/shweta_potekar_einfochips_com/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fshweta%5Fpotekar%5Feinfochips%5Fcom%2FDocuments%2FMachine%5FBackup%2FProjects%2FADI%20DataStorm%2FADI%20DataStormDAQ%5FMilestone%2FM2%2FLinux%20images%2Fad7606b%5Ftei0022%5F02%5Fadi%5Fhdmi%5F20210813%5Fparallel%2Etar%2Egz&parent=%2Fpersonal%2Fshweta%5Fpotekar%5Feinfochips%5Fcom%2FDocuments%2FMachine%5FBackup%2FProjects%2FADI%20DataStorm%2FADI%20DataStormDAQ%5FMilestone%2FM2%2FLinux%20images)

1. Extract the SD card image from the binaries archive using [7-Zip  ](https://www.7-zip.org/download.html)
  
 `Since the file is a tar.gz, two passes of 7-Zip will be required to extract the SD card image file.` 

1. Get disk imaging software [Win32diskimager](http://sourceforge.net/projects/win32diskimager)

4. Insert the SD Adaptor. Use Windows Explorer to determine the drive letter

1. Select the appropriate ___Image File___ as per desired interface used. \
Navigate to _ad7606b_tei0022_02_adi_hdmi_20210813_serial_  if using serial interface. \
**_or_** \
Navigate to _ad7606b_tei0022_02_adi_hdmi_20210813_parallel_  if using parallel interface. 

1. Press the ___Write___ button

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/win32diskimager.jpg" hspace="40"/>

### Modify the SD card image to boot Linux or no-OS

The SD card can boot into a no-OS application or the Linux operating system. This is done by providing selectable u-boot script files on the SD card. 

Open the SD card file system in Windows explorer.

#### Linux bootable SD card image

       make a copy of the u-boot-linux file and rename it u-boot

#### no-OS bootable SD card image

       make a copy of the u-boot-no-os file and rename it u-boot





<br><br>

***

__[Return to AD7606B Quick Start Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7606B-Platform-Quick-Start-Guide)__ \
__[Next - Run the Demonstration Standalone](https://github.com/ArrowElectronics/data-storm-daq/wiki/Run-the-Demonstration-Standalone-(AD7606B))__  \
__[Next - Run the Demonstration Remotely via Ethernet](https://github.com/ArrowElectronics/data-storm-daq/wiki/Run-the-Demonstration-Remotely-via-Ethernet-(AD7606B))__ \
__[Next- Run the Demonstration Standalone no-OS](https://github.com/ArrowElectronics/data-storm-daq/wiki/Run-the-no-OS-Demonstration-Standalone-(AD7606B))__
<br>

