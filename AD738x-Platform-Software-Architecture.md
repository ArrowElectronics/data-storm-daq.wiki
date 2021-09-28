## Overview

The architecture employed on this platform is designed to provide a widely accessible Application Programming Interface (API) for software and hardware developers. The DataStorm DAQ is designed to run the Linux operating system. Product evaluation and application development can be done locally on the DataStorm DAQ or remotely via a PC connection using readily available open-source tools.

## IIO & LibIIO

Linux provides an [Industrial I/O (IIO) subsystem](https://wiki.analog.com/software/linux/docs/iio/iio) for analog-to-digital or digital-to-analog converters (ADCs, DACs). Linux for the DataStorm DAQ includes full IIO driver support. 

[LibIIO](https://wiki.analog.com/resources/tools-software/linux-software/libiio) is a library that has been developed by Analog Devices to ease the development of software interfacing to Linux Industrial I/O (IIO) devices. This library provides an  open-source set of services that can be used by a customer application to access a data converter for data streaming and register configuration

The following third party tools have APIs that support IIO.

* Python
* LabVIEW
* MATLAB
* IIO Oscilloscope
* ACE

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/iio_3rd_party_support2.PNG" width="500" /> 

## Python support for IIO

[Python for ADI Industrial I/O devices](https://wiki.analog.com/resources/tools-software/linux-software/pyadi-iio) (PyADI-IIO) provides device specific Python Interfaces for IIO Drivers. Python developers can access converter data using the PyADI-IIO libraries.

## Embedded Linux Software Stack

The diagram below shows an example of the DataStorm DAQ software stack based on the Linux kernel. This is a full capability, standalone system, based on the Linux kernel, with services for networking, data management, and multi-media. It supports a 1080p HDMI display, keyboard, and mouse. 


<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dsd_linux_sw_stack4.png" width="900" /> 

## Host PC Software Stack

The embedded stack also fully supports interoperability with remote connected PCs. A typical stack on a PC is shown in the diagram below. Readily available Middleware and drivers allow the use of familiar PC development tools to develop custom applications.

Applications built in MATLAB, Python, or C/C++ can use the LibIIO drivers to access ADI devices that are connected to the DataStorm DAQ.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/host_pc_sw_stack.png" width="900" />

## Remote Development Configuration

### Python Application Development

The diagram below shows Python application development on a remote PC.

The DataStorm DAQ is configured with

* Linux kernel and IIO subsystem
* AD738x IIO driver
* IIOD server for network communication

The host PC is configured with

* Windows (or Linux) LibIIO library
* PyADI-IIO library
* Python 3.7 (Command shell or IDE)

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad738x/python_remote_configuration-ad738x.png" width="700" />

### C Application Development

The diagram below shows C application development on a remote host PC.

The DataStorm DAQ is configured with
* Linux kernel and IIO subsystem
* AD738x IIO driver
* IIOD server for network communication

The host PC is configured with

* Windows (or Linux) LibIIO library
* GCC for C program compilation

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad738x/c_remote_configuration-ad738x.png" width="700" />

### MATLAB Application Development

The diagram below shows MATLAB application development on a remote host PC.

The DataStorm DAQ is configured with

* Linux kernel and IIO subsystem
* AD738x IIO driver
* IIOD server for network communication

The host PC is configured with

* Windows (or Linux) LibIIO library
* Licensed version of MATLAB and Simulink
* Communication Toolbox Add-On Installed

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad738x/matlab_remote_configuration-ad738x.png" width="700" />

## Local Development Configuration

### Python Application Development

The diagram below shows Python application development locally on a DataStorm DAQ.

The DataStorm DAQ is configured with

* Linux kernel and IIO subsystem
* AD738x IIO driver
* IIOD server for network communication
* PyADI-IIO library
* Python 3.7 (Command shell or IDE)

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ad738x/python_local_configuration-ad738x.png" width="700" />

<br>
<br>

A snapshot of local Python development on the DataStorm DAQ is shown below.

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad738x/dsd_ad738x_python_local_demo.png" width="900" />  

<br>

### C Application Development

The diagram below shows C application development locally on a DataStorm DAQ.

The DataStorm DAQ is configured with

* Linux kernel and IIO subsystem
* AD738x IIO driver
* IIOD server for network communication

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad738x/c_local_configuration-ad738x.png" width="700" />

<br>
<br>

A snapshot of local C application development on the DataStorm DAQ is shown below.

<img src="https://github.com/ArrowElectronics/data-storm-daq/raw/master/ad738x/dsd_ad738x_c_local_demo.png" width="900" />  

<br>
<br>

Note: [Hdl design](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD738x-Platform-FPGA-Architecture) for AD738x is based on 2wire mode(SDIx2) for max adc data throughput so linux device driver supports only in 2wire mode.<br>
<br>
*** 

<br>

**[Return to AD738x Platform Architecture](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD738x-Platform-Architecture)**

<br>  

<table><tr><td border="0"><i>Information on this site was obtained from</i></td><td>
<a href="https://wiki.analog.com/"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/></a></td></tr></table>