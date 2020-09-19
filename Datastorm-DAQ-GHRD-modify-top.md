## Modify Top-Level HDL

Now that the spi_engine has been added in the lower level ___system_bd___, its I/O pins need to be added to the instantantiation and the top-level I/O ring.

- Open the __system_top.v__ in Quartus Prime and look for __"uncomment"__,
- Search for the 2 commented sections remove the lines containing "/\*" and "\*/",
- Save the file
- Perform the Analysis & Synthesis <img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/synthesis_symbol.png" width="25" /> step to be able to add pin assignments,
- Open a Tcl Console in Quartus Prime by **View -> Utility Windows -> Tcl Console**,
   - At the tcl prompt, type ___source \<repository location\>/hdl/projects/arrow_ghrd/tei0022/partial_source/ad40xx_system_assign.tcl___ to assign I/O pins for the newly added SPI pins.

- Finish compiling the project by pressing the __Start Compilation__ symbol <img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/compile_symbol.png" width="20" />.

<br><br>  
#### [Next - Modify the Linux Kernel](https://github.com/ArrowElectronics/data-storm-daq/wiki/Modify-the-Linux-Kernel)
#### [Return to FMC Card Reference Design](https://github.com/ArrowElectronics/data-storm-daq/wiki/FMC-Card-Reference-Design)
