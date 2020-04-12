# ***Under Construction ***  

## EVAL-CN0363-PMDZ User Guide  


{{:resources:tools-software:linux-software:colorimeter_photo.png?600|}}

The [[adi>CN0363|EVAL-CN0363-PMDZ]] is a dual channel colorimeter featuring a modulated light source transmitter, programmable gain transimpedance amplifiers on each channel, and a very low noise, 24-bit sigma delta ADC. The output of the ADC connects via a standard PMOD connector to a FPGA. The FPGA takes the sampled data from the ADC and implements a synchronous detection algorithm.  
By using modulated light and digital synchronous detection, rather than a constant (dc) source, the system strongly rejects any noise sources at frequencies other than the modulation frequency, providing excellent accuracy.

The dual channel circuit measures the ratio of light absorbed by the liquids in the sample and reference containers at three different wavelengths. This forms the basis of many chemical analysis and environmental monitoring instruments used to measure concentrations and characterize materials through absorption spectroscopy.

<note tip>Further details of the circuit can be found in the circuit note [[adi>CN0363]]</note>

===== Table of Contents =====

People who follow the flow that is outlined, have a much better experience with things. However, like many things, documentation is never as complete as it should be. If you have any questions, feel free to [[.:eval-cn0363-pmdz:help_and_support|ask]].

  - [[.:eval-cn0363-pmdz:introduction|Introduction]]
  - [[.:eval-cn0363-pmdz:hardware|Hardware]]
  - Quick Start Guide
    - [[.:eval-cn0363-pmdz:prerequisites|Hardware setup]]
    - [[.:eval-cn0363-pmdz:quickstart:zynq|Linux on ZED]]
      - [[:resources:tools-software:linux-software:zynq_images#preparing_the_image|Configure a pre-existing SD-Card]]
      - [[:resources:tools-software:linux-software:zynq_images#staying_up_to_date|Update the old card you received with your hardware]]
  - [[.:eval-cn0363-pmdz:software:linux:applications|Linux Software Support]]
    - [[:resources:tools-software:linux-software:colorimeter|EVAL-CN0363-PMDZ Colorimeter Application]]
    - [[.:eval-cn0363-pmdz:software:linux:drivers|Linux device drivers used for the EVAL-CN0363-PMDZ]]
    - [[:resources:tools-software:linux-software:iio_oscilloscope|IIO Scope]]
  - [[.:eval-cn0363-pmdz:reference_hdl|HDL Reference Design]] which you must use in your FPGA.
  - [[.:eval-cn0363-pmdz:help_and_support|Help and Support]]
===== Warning =====

{{page>wiki/common#esd_warning&nofooter&noheader}}