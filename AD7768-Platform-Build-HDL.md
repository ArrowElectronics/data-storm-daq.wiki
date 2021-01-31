# Introduction

This section describes how to download the HDL design from the github repository. The designs can be built by using *make* in a *shell*. The following steps describe how to do this.  A specific example would be

	$ make ad7768evb.tei0022
	
This will build the **Platform Designer&trade;** (formerly called *QSys&trade;*) and **Quartus&reg;** projects, and then generate and compile them. This approach guarantees quality of results for anyone initially working with these designs.

# Building A Cloned HDL Project

### 1 - Create a working directory

Create a directory where all the project repositories can be cloned from github.

- Open a shell in the VM player (Ctrl+Alt+T)

        $ cd ~
        $ mkdir ad7768
  
### 2 - Launch a Nios II Command Shell  

        $ ~/intelFPGA_lite/20.1/nios2eds/nios2_command_shell.sh

### 2 - Clone the HDL repository  
- navigate to the directory where the project will be stored  
  
        $ cd ad7768
        $ git clone https://github.com/ArrowElectronics/hdl.git 
  
- then do the following to update the files in the working tree...  

        $ cd hdl  
        $ git checkout R18.1_TE_DSD_1.3

### 3 - Execute the build  

        $ make ad7768evb.tei0022  
  
The build can take a significant period of time to complete. Open and regularly refresh the ad7768evb_tei0022_quartus.txt file in a text editor to monitor progress. This is located in the hdl/projects/ad7768evb/tei0022 subdirectory.

  
<br>  
   
***  

**[Next - Build Linux / Devicetree](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7768-Platform-Build-Linux-&-the-Devicetree)**  
**[Return - Build the Example Design](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7768-Platform-Build-the-Example-Design)**  
**[Return - AD40xx Platform User Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7768-Platform-User-Guide)**  











