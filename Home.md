Welcome to the MultipleTemplateMatching-KNIME wiki!

## Installation
Install the following extensions in KNIME: 
- `KNIME image processing`   
- `KNIME image processing - Python extension`    
- `KNIME python integration`  

Set up a new pre-configured python environment in Anaconda using the dependency file (see the code tab).  
To do so, once anaconda installed, open the anaconda prompt in the folder containing the environment file and type  
`conda env create -f environment.yml`    

Then set the python environment in KNIME  
_File>Preferences>KNIME>Python_  
and paste the path to the `python.exe` usually in `C:\SomePath\Anaconda\envs\KNIME-TemplateMatching`

Finally download and open the workflow file [Multi-Template matching](https://github.com/acquifer/RoiDetection/blob/master/KNIME/MultiTemplate-NMS/MultiTemplateMatching-NMS.knwf)

Alternatively a pre-configured KNIME installation and Anaconda environment are archived on Zenodo.   
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.2650851.svg)](https://doi.org/10.5281/zenodo.2650851)  
Just unzip the KNIME.zip to have a functional KNIME installation. It is still needed to set the python environment in KNIME.  

Similarly unzip the archived environment in a new subfolder of `C:\SomePath\Anaconda\envs\`.

## Video tutorial

**Click on the images to open the video in Youtube.**  
The video are also hosted on Zenodo and can be cited using the following DOI  
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.2650171.svg)](https://doi.org/10.5281/zenodo.2650171)

[![Video1](http://img.youtube.com/vi/pldrWMJhE3o/0.jpg)](http://www.youtube.com/watch?v=pldrWMJhE3o "Video1")
