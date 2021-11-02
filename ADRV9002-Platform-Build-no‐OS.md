1. Setup up the environment for the project build. Ignore the DS-5 installation warning. It will not be utilized here.

        
         $ /home/soceds/intelFPGA_lite/18.1/embedded/embedded_command_shell.sh  

2. Clone the git repo

         $ cd ~/adrv9002
         $ git clone https://github.com/ArrowElectronics/no-OS.git

3. Change into the new repo

         $ cd no-OS

4. Checkout the 2021_R1 branch

         $ git checkout 2021_R1 

5. Navigate to the adrv9001 project folder.

         $ cd projects/adrv9001

6. Build the project

   1.  To clean Project

                  $ make clean PLATFORM=altera PROJECT_NAME=hwlib

   1.  To build project

                  $ make PLATFORM=altera PROJECT_NAME=hwlib

   1.  To clean all & build project

                  $ make PLATFORM=altera PROJECT_NAME=hwlib ra

   1.  To list all project files

                  $ make PLATFORM=altera PROJECT_NAME=hwlib list




7. The newly created u-boot.scr file will be available in the current working directory and the hwlib.bin file will be available inside the adrv9001/build folder.
<br>
  
***  

**[Next - Update the SD Card (no-OS)](https://github.com/ArrowElectronics/data-storm-daq/wiki/ADRV9002-Platform-Build-Update-the-SD-Card-no%E2%80%90OS)**

**[Return to Build the Example Design](https://github.com/ArrowElectronics/data-storm-daq/wiki/ADRV9002-Platform-Build-the-Example-Design)**  
**[Return to ADRV9002 Platform User Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/ADRV9002-Platform-User-Guide)**  

<br>

<table><tr><td border="0"><i>Information on this site was obtained from</i></td><td>
<a href="https://wiki.analog.com/"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/></a></td></tr></table>