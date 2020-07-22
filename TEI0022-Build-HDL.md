# Introduction

This section describes how to download the HDL design from the github repository. The designs can be built by using *make* in a *shell* (**Nios II&trade; command shell** is preferred, as it is installed with the Quartus&reg; download, and has access to its environment). The following steps describe how to do this.  A specific example would be

	$ make tei0022_ghrd.tei0022
	
This will build the **Platform Designer&trade;** (formerly called *QSys&trade;*) and **Quartus&reg;** projects, and then generate and compile them. This approach guarantees quality of results for anyone initially working with these designs.

# Building A Cloned HDL Project
  
### Follow these steps to...    
-  [launch a shell](#1---launch-a-shell)  
-  [obtain a clone of the HDL repository](#2---clone-the-hdl-repository) 
-  [execute the build](#3---execute-the-build)  

  
### 1 - Launch a Shell  

- Open the NIOS II Command Shell from the Quartus 18.1 release.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/Nios_II_command_shell_select_18p1.png" width="600" />  
  
<br><br>  
The shell will look something like this:  

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/NiosIICmdSh_18p1.PNG" width="700" /> 
 

### 2 - Clone the HDL repository  
- create and navigate to a selected directory where the project will be stored  
  
        $ cd <path to tei0022_ghrd project location on your machine>
        $ mkdir <tei0022_ghrd projectname>
        $ cd <tei0022_ghrd projectname>  
 
  
- exec the clone command  

  ___Note:___ Cloning the HDL project on a Windows PC requires a "git" command. If the NIOS II Command Shell does not recognize the "git" command, add "C:\Program Files\Git\cmd" to the PATH environment variable.
 
 
        $ git clone https://github.com/ArrowElectronics/hdl.git 

  
- then do the following to update the files in the working tree...  

        $ cd hdl  
        $ git checkout R18.1_TE_xxxxx



### 3 - Execute the build  

        $ make tei0022_ghrd.tei0022  
  
The build can take a significant period of time to complete. Open and regularly refresh the tei0022_ghrd_tei0022_quartus.txt file in a text editor to monitor progress. This is located in the hdl/projects/tei0022_ghrd/tei0022 subdirectory.

  
<br>  

**[Next - Build Linux / Devicetree](https://github.com/ArrowElectronics/data-storm-daq/wiki/TEI0022-Build-Linux-&-the-Devicetree)**

**[Return to Build the TEI0022 GHRD](https://github.com/ArrowElectronics/data-storm-daq/wiki/TEI0022-Build-GHRD)**  











