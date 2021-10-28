1. Setup up the environment for the project build. Ignore the DS-5 installation warning. It will not be utilized here.

        $ sudo su
        $ /home/soceds/intelFPGA_lite/18.1/embedded/embedded_command_shell.sh  
  
2. Clone the git repo  

        $ cd ~/ad469x
        $ git clone https://github.com/ArrowElectronics/no-OS.git
  
3. Change into the new repo  
  
        $ cd no-OS  

4. Checkout the 2021_R1 branch  
  
        $ git checkout 2021_R1 
    
5. Navigate to the ad469x_fmcz project folder
  
        $ cd projects/ad469x_fmcz

6. Build the project

   1.  To clean Project

                  $ make clean PLATFORM=altera PROJECT_NAME=hwlib

   1.  To build project

                  $ make PLATFORM=altera PROJECT_NAME=hwlib

7. Build the project
  
        $ ./build.sh

9. The newly created u-boot.scr file will be available in the current working directory and the hwlib.bin file will be available inside the ad469x_fmcz/src folder.

<br>
  
***  

**[Next - Update the SD Card (no-OS)](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD469x-Platform-Build-Update-the-SD-Card-no%E2%80%90OS)**

**[Return to Build the Example Design](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD469x-Platform-Build-the-Example-Design)**  
**[Return to AD469x Platform User Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD469x-Platform-User-Guide)**  

<br>

<table><tr><td border="0"><i>Information on this site was obtained from</i></td><td>
<a href="https://wiki.analog.com/"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/></a></td></tr></table>
