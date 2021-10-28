1. Setup up the environment for the project build. Ignore the DS-5 installation warning. It will not be utilized here.

         $ sudo su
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

         $ ./build.sh

7. The newly created u-boot.scr file will be available in the current working directory and the hwlib.bin file will be available inside the adrv9001/src folder.