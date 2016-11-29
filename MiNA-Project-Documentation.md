#Table of Contents
1. [Introduction](https://github.com/ScienceToolkit/MiNA/wiki/MiNA-Project-Documentation#introduction)  
2. [System Requirements](https://github.com/ScienceToolkit/MiNA/wiki/MiNA-Project-Documentation#system-requirements)  
3. [Installing the Software](https://github.com/ScienceToolkit/MiNA/wiki/MiNA-Project-Documentation#installing-the-software)  
4.[About the Macros](https://github.com/ScienceToolkit/MiNA/wiki/MiNA-Project-Documentation#about-the-macros)  
4.1. [Terminology Used](https://github.com/ScienceToolkit/MiNA/wiki/MiNA-Project-Documentation#terminology-used)  
4.2. [Output Parameters](https://github.com/ScienceToolkit/MiNA/wiki/MiNA-Project-Documentation#output-parameters)  
4.3. [Optional Preprocessing](https://github.com/ScienceToolkit/MiNA/MiNA-Project-Documentation#wiki/optional-preprocessing)  
5. [Macro Usage](https://github.com/ScienceToolkit/MiNA/wiki/MiNA-Project-Documentation#macro-usage)  
5.1. [MiNA Single Image](https://github.com/ScienceToolkit/MiNA/wiki/MiNA-Project-Documentation#mina-single-image)  
5.2. [MiNA Batch Analysis](https://github.com/ScienceToolkit/MiNA/wiki/MiNA-Project-Documentation#mina-batch-analysis)  
6. [Limitations](https://github.com/ScienceToolkit/MiNA/wiki/MiNA-Project-Documentation#limitations)  
7. [Bibliography](https://github.com/ScienceToolkit/MiNA/wiki/MiNA-Project-Documentation#bibliography)  

#Introduction
The Mitochondrial Network Analysis (MiNA) macro tools were developed for ImageJ to provide biologists studying mitochondrial network morphology and dynamics with a simple, effective method of quantifying mitochondrial network morphology in images of cultured adherent animal cells. Mitochondrial network morphology is a dynamic characteristic of cells that is related to the efficiency of oxidative phosphorylation, cell cycle phase, apoptotic cell death, and other important aspects of normal and aberrant cell physiology. MiNA is based on a foundation of analytical techniques that have been developed by  various authors.  The work is largely inspired by previous work conducted by Nikolaisen _et al_ (2014).

MiNA uses existing ImageJ plugins and additional processing to provide a rapid method for measuring parameters related to mitochondrial network morphology. This documentation describes the measurements made using MiNA, how the measurements are made, and the limitations of the measurements. The basic algorithm used by the plugin for preprocessing the images and analyzing the mitochondrial network morphology is described in detail and the reasoning for each step explained.

#System Requirements
MiNA was produced for use in [ImageJ](https://imagej.nih.gov/ij/index.html) and [FIJI](https://fiji.sc/) software platforms. If using FIJI, all necessary plugins are present for using the tool and MiNA may simply be installed and used. Both of these image processing packages will run on Windows, Mac OS, and Linux operating systems. For use with ImageJ, additional plugins are required and are listed below.  

1. [AnalyzeSkeleton - 	Ignacio Arganda-Carreras](http://imagej.net/AnalyzeSkeleton)  
2. [Bio-Formats - Open Microscopy Environment](http://imagej.net/Bio-Formats)  
3. [Enhance Local Contrast (CLAHE) - Stephen Saalfeld](http://imagej.net/Enhance_Local_Contrast_(CLAHE))  

#Installing the Software
1. Download and install FIJI according to the documentation on the software web page.  
2. Download the MiNA Single Image or Batch Analysis macros.  
3. Install the macro tool by opening FIJI, then _clicking Plugins -> Macros -> Install_. Select the appropriate downloaded file (either MiNA Single Image.ijm or MiNA Batch Analysis.ijm) and click OK to proceed. A new icon will appear in the toolbar if it successfully installs as shown below in figure 1. 

#About the Macros
##Terminology Used
The macro tools operate to summarize the morphological characteristics of the mitochondrial material using

#Bibliography
Nikolaisen, J. et al., 2014. Automated quantification and integrative analysis of 2D and 3D mitochondrial shape and network properties. PLoS ONE, 9(7), pp.1–16.




