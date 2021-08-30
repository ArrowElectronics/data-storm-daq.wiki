1. Setup up the environment for the project build. Ignore the DS-5 installation warning. It will not be utilized here.

        $ sudo su
        $ /home/soceds/intelFPGA_lite/18.1/embedded/embedded_command_shell.sh  
  
2. Clone the git repo  

        $ cd ~/ad7606b
        $ git clone https://github.com/ArrowElectronics/no-OS.git
  
3. Change into the new repo  
  
        $ cd no-OS  

4. Checkout the 2021_R1 branch  
  
        $ git checkout 2021_R1 
    
5. Navigate to the ad7606b-fmcz project folder
  
        $ cd projects/ad7606b-fmcz

6. Navigate to src/ to open hwlib.c file using the preferred editor of your choice.
  
        $ cd src/
        $ gedit hwlib.c

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad7606b/ad7606b_no-OS_fileexplore.png" width="900" />
<br>

7. Choose to build either Parallel Interface or Serial Interface operation by defining the macro **PARALLEL_SERIAL** as _0_ or _1_ respectively.

_NOTE: Choosing either of the interfaces requires its specific [HDL](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7606B-Platform-Build-HDL) to be built as well._

**Parallel Interface**

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad7606b/ad7606b_no-OS_parallel_build.png" width="600" />
<br>

**Serial Interface**

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad7606b/ad7606b_no-OS_serial_build.png" width="600" />
<br>

8. Build the project
  
        $ ./build.sh

9. The newly created u-boot.scr file will be available in the current working directory and the hwlib.bin file will be available inside the ad7606b-fmcz/src folder.

<br>
  
***  

**[Next - Update the SD Card (no-OS)](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7606B-Platform-Build-Update-the-SD-Card-no%E2%80%90OS)**

**[Return to Build the Example Design](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7606B-Platform-Build-the-Example-Design)**  
**[Return to AD7606B Platform User Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7606B-Platform-User-Guide)**  

<br>

<table><tr><td border="0"><i>Information on this site was obtained from</i></td><td>
<a href="https://wiki.analog.com/"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/></a></td></tr></table>
