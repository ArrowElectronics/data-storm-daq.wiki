A Linux host is required to build the Bootloader, Linux Kernel & Linux Device Tree.

A dedicated Linux host running Ubuntu 16.04 LTS is necessary for this purpose. The reader can also make use of an available Ubuntu 16.04 LTS Virtual Machine. See below for details.

### Install the VM and software  

## Virtual Machine
A Virtual Machine (_VM_) running a Linux OS, is required when building the kernel, device tree and uboot for the target board. The VM needs to run inside of a player like _VMware_&reg;.

A core i5 or i7 machine is required with at least 100 Gbytes of free disk space. The VM includes the Quartus and SoC EDS development tools. 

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

<br>  

***

<br>

**[Next - Bootloader](https://github.com/ArrowElectronics/data-storm-daq/wiki/Bootloader)**  
**[Return to Golden Hardware Reference Design](https://github.com/ArrowElectronics/data-storm-daq/wiki/Golden-Hardware-Reference-Design)**  
**[Return - GSRD](https://github.com/ArrowElectronics/data-storm-daq/wiki/Golden-System-Reference-Design-(GSRD))**
