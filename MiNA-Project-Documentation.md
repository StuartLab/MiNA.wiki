# Introduction
---
The Mitochondrial Network Analysis (MiNA) macro tools were developed for ImageJ to provide biologists studying mitochondrial network morphology and dynamics with a simple, effective method of quantifying mitochondrial network morphology in images of cultured adherent animal cells. Mitochondrial network morphology is a dynamic characteristic of cells that is related to the efficiency of oxidative phosphorylation, cell cycle phase, apoptotic cell death, and other important aspects of normal and aberrant cell physiology. MiNA is based on a foundation of analytical techniques that have been developed by  various authors.  It combines lessons learned from these studies to produce a simple solution to the problem of quantifying the extent of mitochondrial fusion.  

MiNA uses existing ImageJ plugins and additional processing to provide a rapid method for measuring parameters related to mitochondrial network morphology. This documentation describes the measurements made using MiNA, how the measurements are made, and the limitations of the measurements. The basic algorithm used by the plugin for preprocessing the images and analyzing the mitochondrial network morphology is described in detail and the reasoning for each step explained.

#System Requirements
---
MiNA was produced for use in [ImageJ](https://imagej.nih.gov/ij/index.html) and [FIJI](https://fiji.sc/) software platforms. If using FIJI, all necessary plugins are present for using the tool and MiNA may simply be installed and used. Both of these image processing packages will run on Windows, Mac OS, and Linux operating systems. For use with ImageJ, additional plugins are required and are listed below.  

1. [AnalyzeSkeleton - 	Ignacio Arganda-Carreras](http://imagej.net/AnalyzeSkeleton)  
2. [Bio-Formats - Open Microscopy Environment](http://imagej.net/Bio-Formats)  
3. [Enhance Local Contrast (CLAHE) - Stephen Saalfeld](http://imagej.net/Enhance_Local_Contrast_(CLAHE))  

#Installing the Software
---
1. Download and install FIJI according to the documentation on the software webpage.  
2. Download the MiNA Single Image or Batch Analysis macros.  
3. Install the macro tool by opening FIJI, then _clicking Plugins -> Macros -> Install_. Select the appropriate downloaded file (either MiNA Single Image.ijm or MiNA Batch Analysis.ijm) and click OK to proceed. A new icon will appear in the toolbar if it successfully installs as shown below in figure 1.  


