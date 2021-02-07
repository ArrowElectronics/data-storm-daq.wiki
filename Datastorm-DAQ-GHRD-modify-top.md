## Modify Top-Level HDL

Now that the spi_engine has been added in the lower level ___system_bd___, its I/O pins need to be added to the instantantiation and the top-level I/O ring. If the Quartus project is not already open, follow the next two steps:

- Open [Quartus&reg; 20.1](https://www.youtube.com/watch?v=Ah6XQUHTumo)

        $ ~/intelFPGA_lite/20.1/quartus/bin/quartus &

- Use the **New Project Wizard** to create a new project.

        File --> Open Project
        Enter the path to the project file /home/soceds/datastorm_daq/hdl/projects/arrow_ghrd/tei0022/partial_source/system_top.qpf


- Open the __system_top.v__ in Quartus and look for __"uncomment"__,
- Search for the 2 commented sections. Remove the lines containing "/\*" and "\*/",
- Save the file

- Before pin assignment can be done, the design has to at least be analyzed. To do so, perform the **Analysis & Synthesis** by pressing the <img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/synthesis_symbol.png" width="25" valign="middle" /> symbol,
- After the above step is completed, Open a Tcl Console in [Quartus Prime](https://www.youtube.com/watch?v=f2UQjNAfcOY) by selecting `View -> Utility Windows -> Tcl Console`,
- At the tcl prompt, type (or copy and paste from here) to run the Tcl script which assigns the FPGA pins
<div style="width:150px;">
    <table border="0" cellpadding="3px">
         <tr>
            <td nowrap="nowrap"> &nbsp;&nbsp;&nbsp;<code>$ source ~/datastorm_daq/hdl/projects/arrow_ghrd/tei0022/partial_source/ad40xx_system_assign.tcl </code>  </td>
        </tr>
    </table>
</div>

- Finish compiling the project by pressing the __Start Compilation__ symbol <img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/compile_symbol.png" width="20" valign="middle" />. A % completion status can be observed in the bottom right corner of the Quartus window.

<br><br>  
#### [Next - Modify the Linux Kernel](Modify-the-Linux-Kernel)
#### [Add an FMC Card to the GSRD](https://github.com/ArrowElectronics/data-storm-daq/wiki/Add-an-FMC-Card-to-the-GSRD)
