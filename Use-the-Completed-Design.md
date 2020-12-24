## Acquiring Source Files    
  
- Open a shell (Ctrl+Alt+T)

- navigate to the datastorm_daq directory  
  
        $ cd ~/datastorm_daq
  
- clone the HDL repository 

        $ git clone https://github.com/ArrowElectronics/hdl.git 

  
- then do the following to update the files in the working tree...  

        $ cd hdl  
        $ git checkout R18.1_TE_DSD_1.3

- copy the completed files to the partial source directory

        $ cp -R ~/datastorm_daq/hdl/projects/arrow_ghrd/tei0022/complete_design/ghrd_ad40xx ~/datastorm_daq/hdl/projects/arrow_ghrd/tei0022/partial_source


<br>  

**[Next - Build Bootloader/ Devicetree](https://github.com/ArrowElectronics/data-storm-daq/wiki/Bootloader)** <br> 
**[Back to Golden Hardware Reference Design](https://github.com/ArrowElectronics/data-storm-daq/wiki/Golden-Hardware-Reference-Design)**