# Introduction

This section describes how to download the HDL design from the github repository. The designs can be built by using *make* in a *shell*. The following steps describe how to do this which conclude by calling a makefile with the make command.

This will build the Platform Designer™ (formerly called QSys™) and Quartus® projects, and then generate and compile them. This approach guarantees quality of results for anyone initially working with these designs.

# Building A Cloned HDL Project

### 1 - Create a working directory

Create a directory where all the project repositories can be cloned from github.

- Open a shell in the VM player (Ctrl+Alt+T)

        $ cd ~
        $ mkdir ad469x
  
### 2 - Launch a Nios II Command Shell  

        $ ~/intelFPGA_lite/20.1/nios2eds/nios2_command_shell.sh

### 2 - Clone the HDL repository  
- navigate to the directory where the project will be stored  
  
        $ cd ad469x
        $ git clone https://github.com/ArrowElectronics/hdl.git 
  
- then do the following to update the files in the working tree...  

        $ cd hdl  
        $ git checkout R20.1_TE_DSD_1.0

### 3 - Execute the build  

        $ cd projects/ad469x_fmc/tei0022/   
        $ make  

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad469x/ad4696_hdl_build.png" width="600" />

The build can take a significant period of time to complete. Open and regularly refresh the ad469x_fmc_tei0022_quartus.log file in a text editor to monitor progress. This is located in the hdl/projects/ad469x_fmc/tei0022 subdirectory.

  
<br>  
   
***  

**[Next - Build uboot](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD469x-Platform-Build-uboot)**  

**[Return to Build the Example Design](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD469x-Platform-Build-the-Example-Design)**  
**[Return to AD469x Platform User Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD469x-Platform-User-Guide)**  

