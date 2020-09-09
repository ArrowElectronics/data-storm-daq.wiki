In computing, a [Device Tree](https://en.wikipedia.org/wiki/Device_tree) is a data structure describing the hardware components of a particular computer so that the operating system's kernel can use and manage those components, including the CPU or CPUs, the memory, the buses and the peripherals.

Useful reference material for Device Tree implementation can be found here
* [Device Tree specification](https://github.com/devicetree-org/devicetree-specification/releases/tag/v0.3)
* [Kernel Device Tree bindings for FPGAs](https://www.kernel.org/doc/Documentation/devicetree/bindings/fpga/fpga-region.txt)
* [Device Tree usage](https://elinux.org/Device_Tree_Usage)

Specific Linux Device Trees are published by board providers and can be found in the /linux/arch/arm/boot/dts directory.

 

# Table of Contents

1. [Build with provided Virtual Machine](#build-with-provided-virtual-machine)
2. [Build with user Linux Host](#build-with-user-linux-host) 

## Build with provided Virtual Machine  
1. Source the environment   

        $ source ~/gcc-linaro/gcc-linaro-5.5.0-2017.10-x86_64_arm-linux-gnueabi/env.sh  
  
2. Clone the git repo  

        $ git clone https://github.com/ArrowElectronics/linux.git 
  
3. Change into the new repo  
  
        $ cd linux  

4. Check out the Altera 4.14 branch  
  
        $ git checkout altera_4.14 
  
5. Set the defconfig  

        $ make socfpga_tei0022_adi_defconfig  
  
6. Build the kernel  
  
        $ make zImage  
  
7. Build the device tree blob  

        $ make socfpga_cyclone5_tei0022_03_ad4020.dtb 

## Build with user Linux Host  
### a - Setting up the tool chain  
  
1. Download the [Linaro toolchain](https://releases.linaro.org/components/toolchain/binaries/latest-5/arm-linux-gnueabi/gcc-linaro-5.5.0-2017.10-x86_64_arm-linux-gnueabi.tar.xz)  
  

2. Create a directory where the toolchain will be extracted  
  
        $ mkdir ~/gcc-linaro  

3. Change into the new directory  

        $ cd ~/gcc-linaro  

4. Extract the toolchain  

        $ tar xzf ~/Downloads/gcc-linaro-5.5.0-2017.10-x86_64_arm-linux-gnueabi.tar.xz  
  
5. Create a simple script in your favorite text editor to setup the build in environment.  
Call it _env.sh_ in _~/gcc-linaro/gcc-linaro-5.5.0-2017.10-x86_64_arm-linux-gnueabi_  
  
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/build_env_script.PNG" width="700" />
  
<br><br>
### b - Building the Kernel and Device Tree  
  

1. Source the environment  

        $ source ~/gcc-linaro/gcc-linaro-5.5.0-2017.10-x86_64_arm-linux-gnueabi/env.sh  
  
2. Clone the git repo  

        $ git clone https://github.com/ArrowElectronics/linux.git 
  
3. Change into the new repo  
  
        $ cd linux  

4. Check out the Altera 4.14 branch  
  
        $ git checkout altera_4.14  
  
5. Set the defconfig  

        $ make socfpga_tei0022_adi_defconfig  
  
7. Build the device tree blob  

        $ make socfpga_cyclone5_tei0022_03_ad4020.dtb  
  
 
