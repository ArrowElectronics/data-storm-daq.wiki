# Create the project framework

- Open Quartus&reg; 18.1

- Use the **New Project Wizard** to create a new project. 
- Set up the Project’s working directory (no spaces in folder or project names), Project Name to be **system_top**, and click **Next**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/project_name.png" width="500" />  
  
- On the next screen select **Empty project** and click **Next**. 
- On the next **Add Files** screen, click **Next** without adding files. 
- On the next screen, select a device. Use the filtering boxes or scroll through the list of available **Cyclone&reg; V SE Mainstream** devices to arrive at the **5CSEMA5F31C8** and select it then click **Next**, then **Finish**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/device_selection.png" width="600" />

- Add the Analog Devices&reg; libraries to Quartus Prime
   - In Quartus, clickthe __Assignments__ drop-down menu and select __Settings__
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/assignment_settings.png" width="300" />

   - Select the ___IP Catalog Search Locations___ in the left margin under the ___IP Settings___
   - In both panes, add the \<path to the cloned repository folder\>/library as shown below.
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/IP_search_path.png" width="700" />

<br>  
<br>  

**[Next - Create Processor System](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-create-hps)**
