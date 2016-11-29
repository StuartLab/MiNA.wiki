# Introduction
---
The Mitochondrial Network Analysis (MiNA) macro tools were developed for ImageJ to provide biologists studying mitochondrial network morphology and dynamics with a simple, effective method of quantifying mitochondrial network morphology in images of cultured adherent animal cells. Mitochondrial network morphology is a dynamic characteristic of cells that is related to the efficiency of oxidative phosphorylation, cell cycle phase, apoptotic cell death, and other important aspects of normal and aberrant cell physiology. MiNA is based on a foundation of analytical techniques that have been developed by  various authors.  It combines lessons learned from these studies to produce a simple solution to the problem of quantifying the extent of mitochondrial fusion.  

MiNA uses existing ImageJ plugins and additional processing to provide a rapid method for measuring parameters related to mitochondrial network morphology. This documentation describes the measurements made using MiNA, how the measurements are made, and the limitations of the measurements. The basic algorithm used by the plugin for preprocessing the images and analyzing the mitochondrial network morphology is described in detail and the reasoning for each step explained.

#System Requirements
---
MiNA was produced for use in [ImageJ](https://imagej.nih.gov/ij/index.html) and [FIJI](https://fiji.sc/) software platforms. If using FIJI, all necessary plugins are present for using the tool and MiNA may simply be installed and used. Both of these image processing packages will run on Windows, Mac OS, and Linux operating systems. 
