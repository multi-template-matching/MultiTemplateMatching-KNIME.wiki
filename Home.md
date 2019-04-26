Welcome to the MultipleTemplateMatching-KNIME wiki!

## Citation
If you use this implementation for your research, please cite:
  
_Multi-Template Matching: a versatile tool for object-localization in microscopy images;_  
_Laurent SV Thomas, Jochen Gehrig_  
_bioRxiv 619338; doi: https://doi.org/10.1101/619338_

## Licence
<a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-nc-sa/4.0/88x31.png" /></a><br />The content of this wiki (including illustrations and videos) is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/4.0/">Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License</a>.

## Origin of the work
This work has been part of the PhD project of **Laurent Thomas** under supervision of **Dr. Jochen Gehrig** at:  
  
ACQUIFER a division of DITABIS AG  
Digital Biomedical Imaging Systems AG  
Freiburger Str. 3  
75179 Pforzheim  

<img src="https://github.com/acquifer/RoiDetection/blob/master/Images/Acquifer_Logo_60k_cmyk_300dpi.png" alt="Fish" width="400" height="80">     

## Funding
This project has received funding from the European Union’s Horizon 2020 research and innovation program under the Marie Sklodowska-Curie grant agreement No 721537 ImageInLife.  

<p float="left">
<img src="https://github.com/acquifer/RoiDetection/blob/master/Images/ImageInlife.png" alt="ImageInLife" width="130" height="100">
<img src="https://github.com/acquifer/RoiDetection/blob/master/Images/MarieCurie.jpg" alt="MarieCurie" width="130" height="130">
</p>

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
