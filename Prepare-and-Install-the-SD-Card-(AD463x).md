This can be done with a Windows host. Follow the instructions included in the case in which your kit was shipped to determine whether this step is required or check the contents of the SD card on your host file system.  If you don't see the image already installed, then proceed with the instructions below.  


### Copy the bootable image to the SD card using a Windows host

1. Download the SD card image [ad4696_tei0022_03_adi_hdmi_20211122.tar.gz](https://datastormdaq.s3.us-east-2.amazonaws.com/ad4696_tei0022_03_adi_hdmi_20211122.tar.gz)

1. Extract the SD card image from the binaries archive using [7-Zip  ](https://www.7-zip.org/download.html)
  
 `Since the file is a tar.gz, two passes of 7-Zip will be required to extract the SD card image file.` 

1. Get disk imaging software [Win32diskimager](http://sourceforge.net/projects/win32diskimager)

4. Insert the SD Adaptor. Use Windows Explorer to determine the drive letter

1. Select the ___Image File___. Navigate to _ad4696_tei0022_03_adi_hdmi_20211122_ 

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

__[Return to AD463x Quick Start Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD463x-Platform-Quick-Start-Guide)__ \
__[Next - Run the Demonstration Standalone](https://github.com/ArrowElectronics/data-storm-daq/wiki/Run-the-Demonstration-Standalone-(AD463x))__  \
__[Next - Run the Demonstration Remotely via Ethernet](https://github.com/ArrowElectronics/data-storm-daq/wiki/Run-the-Demonstration-Remotely-via-Ethernet-(AD463x))__ \
__[Next- Run the Demonstration Standalone no-OS](https://github.com/ArrowElectronics/data-storm-daq/wiki/Run-the-no%E2%80%90OS-Demonstration-Standalone-(AD463x))__
<br>

