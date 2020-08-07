## Top-Level design

Import the top-level files using the Quartus Prime window using __Project -> Add/Remove Files in project …__,
- Navigate to the folder you placed the 3 required files in, and add the **<repository>/system_top.v**,
- Add the **system_bd.qip** located in **<project folder>/system_bd/synthesis/**, 
- Add the timing constraints file **<repository>/system_constr.sdc**
- Click **OK** in the Settings window.

The top level requires a 12-bit DDIO element. 
- Select the IP Catalog <img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/ip_catalog_symbol.png" width="20" /> from the tool bar. 
- Search for DDIO and double-click the **ALTDDIO_OUT**,
- Give it the name **ddr12** and Click **OK**. 
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/save_DDIO.png" width="400" /> 

- In the MegaWizard, set the width to 12 and click **Finish**.
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/altddio.png" width="600" /> 

- Perform the Analysis & Synthesis step to be able to add pin assignments,
- Open a Tcl Console in Quartus Prime by **View -> Utility Windows -> Tcl Console**,
   - At the tcl prompt, source the **<repository>/tei0022_system_assign.tcl**

- Finish compiling the project by pressing the __Start Compilation__ symbol <img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/compile_symbol.png" width="20" />.

<br><br>  
#### [Next - Build Linux / Devicetree](https://github.com/ArrowElectronics/data-storm-daq/wiki/TEI0022-Build-Linux-&-the-Devicetree)

#### [Return to Building the GHRD](https://github.com/ArrowElectronics/data-storm-daq/wiki/Building-the-GHRD)

