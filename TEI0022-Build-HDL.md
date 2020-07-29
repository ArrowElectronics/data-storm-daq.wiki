# Introduction

This section describes how to download the design files needed from the github repository and create the GHRD project from the ground up.

Files needed:

| File | Description |
| --- | --- |
|system_top.v | top-level Verilog file |
|tei0022_system_assign.tcl| Pin Assignment |
|system_constr.sdc | Timing Constraints |


# Building the GHRD Project

## Create the project framework

- Open Quartus&reg; 18.1

- Use the **New Project Wizard** to create a new project. 
- Set up the Project’s working directory (no spaces in folder or project names), Project Name to be **system_top**, and click **Next**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/project_name.png" width="500" />  
  
- On the next screen select **Empty project** and click **Next**. 
- On the next **Add Files** screen, click **Next** without adding files. 
- On the next screen, select a device. Use the filtering boxes or scroll through the list of available **Cyclone&trae; V SE Mainstream** devices to arrive at the **5CSEMA5F31C8** and select it then click **Next**, then **Finish**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/device_selection.png" width="600" />  

## Create the Processor System using Platform Designer

- Open Platform Designer from Quartus via one of the 2 methods below: 
   - Tools -> Platform Designer menu, or 
   - Click on its icon in the tool bar. 
A blank project is created with a default name of unsaved.qsys. 
- Do a File -> Save As … to give it the name **system_bd**.

<br>  

**[Next - Build Linux / Devicetree](https://github.com/ArrowElectronics/data-storm-daq/wiki/TEI0022-Build-Linux-&-the-Devicetree)**

**[Return to Build the TEI0022 GHRD](https://github.com/ArrowElectronics/data-storm-daq/wiki/TEI0022-Build-GHRD)**  











