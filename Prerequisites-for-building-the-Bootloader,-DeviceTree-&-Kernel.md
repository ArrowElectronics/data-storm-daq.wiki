A Linux host running Ubuntu 16.04 LTS  is required to build the Bootloader, Linux Kernel & Linux Device Tree.
A Virtual Machine (_VM_) is provided to the reader for this purpose. For convenience, the VM also includes the Quartus and SoC EDS development tools. These are used to build the Golden Hardware Reference Design (GHRD).

### Install the VM and software  

A core i5 or i7 machine is required with at least 100 Gbytes of free disk space. 

### Getting a VM
1. Download a [VMware Workstation Player&reg;](https://www.vmware.com/products/workstation-player/workstation-player-evaluation.html) and install it.
1. Download the Arrow [Ubuntu-64bit](https://s3.amazonaws.com/arrow_sjk/socfpga_workshop/Ubuntu+64-bit.7z) VM and unzip it.
3. Open the VMware Workstation Player.
    1. Click on the \"*Open a Virtual Machine*\"
    2. Navigate to the unzipped \"*Ubuntu 64-bit.vmx*\" file and double-click it.
4. Click \"*Play virtual machine*\". You will be asked about copying or moving it, select \"*I Copied it*\"
You should see the Ubuntu 64-bit VM in the image below:
5. The password for this Virtual Machine is *soceds1*
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/Ubuntu.png" width="700" hspace="40"/> 

<br><br>  

## Create a working directory

Create a directory where the hdl and linux repositories can be cloned from github.

* Open a shell in the VM player (Ctrl + Alt + T)

        $ cd ~

        $ mkdir datastorm_daq

<br>

**[Next - Golden Hardware Reference Design](https://github.com/ArrowElectronics/data-storm-daq/wiki/Golden-Hardware-Reference-Design)**   
**[Return - GSRD](https://github.com/ArrowElectronics/data-storm-daq/wiki/Golden-System-Reference-Design-(GSRD))**
