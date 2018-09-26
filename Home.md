# WADlab2_MR Module

## Summary
Matlab based MRI analysis module for WADQC2 software
This module was compiled with Matlab 2018a for Linux and requires installation of the Matlab runtime engine.

## Status
Development. Config files need update.

## Dependencies
### Custom
Matlab Component Runtime (MCR) engine.

Download and install the Matlab Runtime engine (MCR) version 2018a / MCR 9.4:

```
mkdir MCR_install
cd MCR_install
wget http://ssd.mathworks.com/supportfiles/downloads/R2018a/deployment_files/R2018a/installers/glnxa64/MCR_R2018a_glnxa64_installer.zip
unzip MCR_R2018a_glnxa64_installer.zip
# non-interactive installation with supported install location
./install -mode silent -agreeToLicense yes -destinationFolder $HOME/MATLAB_Runtime
```

Recommended install location for the runtime engine (MCR) is $HOME/MATLAB_Runtime (e.g. /home/wad/MATLAB_Runtime)
Install as WAD user.

Also supported is the default location /usr/local/MATLAB/MATLAB_Runtime
In this case installation of MCR requires root previleges.

If the above download address isn't working locate it here:
http://www.mathworks.com/products/compiler/mcr/index.html

### Packages (apt/yum)
* Ubuntu 16.04: none
* CentOS 7: libXp (`sudo yum install libXp`)

### Packages (pip)

* pydicom

## Acquisition protocol
Refer to NVKF recommendations on QC of imaging modalities.

<FIXME: Protocol descriptions to be added to this wiki.>

## Selector

### input data
The analysis module expects a dicom_study.

### config
Example config file for GE is included.
<FIXME: add Siemens, Philips and Toshiba.>

Detailed description of config can be found on the [Functionality](https://github.com/MedPhysQC/WADlab2_MR/wiki/Functionality) page.

### meta
Default functionality.

### rules
Default functionality.

## Analysis
Detailed description of analysis can be found on the [Functionality](https://github.com/MedPhysQC/WADlab2_MR/wiki/Functionality) page.



***

**TODO: translate/update WAD1 WIKI.**

For now refer to [https://github.com/wadqc/WAD_AnalysisMatlab/wiki/WAD_MR](https://github.com/wadqc/WAD_AnalysisMatlab/wiki/WAD_MR).

Up-to-date version of the source code WADlab2_MR [WAD_MR] and WADlab2_MG [WAD_MG] may also be found in this repository.
