The architecture employed on this platform is designed to provide a widely accessible Application Programming Interface (API) for software and hardware developers. The DataStorm DAQ is designed to run the Linux operating system. Every reference design (such as the AD7768) is complete with converter-specific device driver support. 

Linux provides an Industrial I/O (IIO) subsystem for analog-to-digital or digital-to-analog converters (ADCs, DACs). Linux for the DataStorm DAQ includes full IIO driver support. 

libiio is a library that has been developed by Analog Devices to ease the development of software interfacing to Linux Industrial I/O (IIO) devices. 

The following third party tools have APIs that support IIO.

Python
LabVIEW
MATLAB
IIO Oscilloscope
ACE

## Python support for IIO

Python for ADI Industrial I/O devices (PyADI-IIO) provides device specific Python Interfaces For IIO Drivers. Python developers can easily access converter data using the PyADI-IIO libraries.


<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/dsd_python_capture2.png" width="700" />  

**[Return to AD7768 Platform Architecture](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD7768-Platform-Architecture)**