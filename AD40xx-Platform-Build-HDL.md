# Introduction

This section describes how to download the HDL design from the github repository. The designs can be built by using *make* in a *shell*. The following steps describe how to do this which conclude by calling a makefile with the make command.
	
This will build the **Platform Designer&trade;** (formerly called *QSys&trade;*) and **Quartus&reg;** projects, and then generate and compile them. This approach guarantees quality of results for anyone initially working with these designs.

# Building A Cloned HDL Project

### 1 - Create a working directory

Create a directory where all the project repositories can be cloned from github.

- Open a shell in the VM player (Ctrl+Alt+T)

        $ cd ~
        $ mkdir ad40xx
  
### 2 - Launch a Nios II Command Shell  

        $ ~/intelFPGA_lite/20.1/nios2eds/nios2_command_shell.sh

### 2 - Clone the HDL repository  
- navigate to the directory where the project will be stored  
  
        $ cd ad40xx
        $ git clone https://github.com/ArrowElectronics/hdl.git 
  
- then do the following to update the files in the working tree...  

        $ cd hdl  
        $ git checkout R18.1_TE_DSD_1.3

### 3 - Execute the build  

        $ make ad40xx_fmc.tei0022  
  
The build can take a significant period of time to complete. Open and regularly refresh the ad40xx_fmc_tei0022_quartus.log file in a text editor to monitor progress. This is located in the hdl/projects/ad40xx_fmc/tei0022 subdirectory.

  
<br>  
   
***  

<br>

**[Next - Build Linux / Devicetree](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD40xx-Platform-Build-Linux-&-the-Devicetree)**  

**[Return to Build the Example Design](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD40xx-Platform-Build-the-Example-Design)**  
**[Return to AD40xx Platform User Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD40xx-Platform-User-Guide)**  


<br>

<table><tr><td border="0"><i>Information on this site was obtained from</i></td><td>
<a href="https://wiki.analog.com/"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/></a></td></tr></table>









