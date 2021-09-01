This can be done with a Windows host. Follow the instructions included in the case in which your kit was shipped to determine whether this step is required. Or check the contents of the SD card on your host file system.  If you don't see the image already installed, then proceed with the instructions below.  


### Copy the bootable image to the SD card using a Windows host

1. Download the SD card image [ad7768-1_tei0022_03_adi_hdmi_20210831.tar.gz](https://arrowelectronics-my.sharepoint.com/:u:/r/personal/shweta_potekar_einfochips_com/Documents/Machine_Backup/Projects/ADI%20DataStorm/ADI%20DataStormDAQ_Milestone/M2/Linux%20images/ad7768-1_tei0022_03_adi_hdmi_20210831.tar.gz?csf=1&web=1&e=DfVwsu)

1. Extract the SD card image from the binaries archive using [7-Zip  ](https://www.7-zip.org/download.html)
  
 `Since the file is a tar.gz, two passes of 7-Zip will be required to extract the SD card image file.` 

1. Get disk imaging software [Win32diskimager](http://sourceforge.net/projects/win32diskimager)

4. Insert the SD Adaptor. Use Windows Explorer to determine the drive letter

1. Select the ___Image File___. Navigate to _ad7768-1_tei0022_03_adi_hdmi_20210831_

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

__[Return to AD7768-1 Quick Start Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7768‐1-Platform-Quick-Start-Guide)__
<br>
__[Next - Run the Demonstration Standalone](https://github.com/ArrowElectronics/data-storm-daq/wiki/Run-the-Demonstration-Standalone-(AD7768‐1))__  or
<br>
__[Next - Run the Demonstration Remotely via Ethernet](https://github.com/ArrowElectronics/data-storm-daq/wiki/Run-the-Demonstration-Remotely-via-Ethernet-(AD7768‐1))__ or
<br>
__[Next- Run the Demonstration Standalone no-OS](https://github.com/ArrowElectronics/data-storm-daq/wiki/Run-the-Demonstration-Standalone-no%E2%80%90OS-(AD7768%E2%80%901))__
<br>




