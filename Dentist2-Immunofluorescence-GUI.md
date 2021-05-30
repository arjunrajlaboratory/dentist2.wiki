D2IF
==========
This repository contains tools to help analyze immunofluorescence data from large image scans. Example input and output data are available on Dropbox [here](https://www.dropbox.com/sh/djy9mock6vp5j2d/AADqZDtkAEROWK7Jh85oCE68a?dl=0).  

Table of contents
=================
* [D2IF](#d2IF)
* [Dependencies](#dependencies)
* [Constraints](#constraints)
* [Expected input](#expected-input)
* [Quick start](#quick-start)
* [D2IFGUI](#d2IFGUI)
  * [Adding and deleting nuclei](#Adding-and-deleting-nuclei)
  * [Masking cells](#masking-cells)
  * [Masking the image](#masking-the-image)
* [Cellpose](#cellpose)
* [Troubleshooting](#troubleshooting)

Dependencies
============
Please see the Dentist2 [homepage](https://github.com/arjunrajlaboratory/dentist2/) for information on software dependencies. 

Expected input
==============
Dentist2IF expects images from a **tiled rectangular scan** in a **single z-plane**. Future updates may enable averaging or max-merge over multiple z-planes. For now, if your scan contains multiple z-planes, only the first z-plane will be read into the GUI.

Your scan may contain one or more fluorescence channels in the set: ['DAPI', 'YFP', 'GFP', 'CY3', 'A594', 'CY5', 'A647' '700' or 'CY7']. If you'd like to process other fluorescence channels, you may need to modify the map in +d2utils/readND2Channels.m. 

If you'd like to quantify nuclear fluorescence or use nuclei to identify cells, Dentist2IF can use DAPI images to auto-segment nuclei.

Constraints on segmenting objects
=================================
Using the Dentist2 IF GUI, you can segment and analyze two types of objects, arbitrarily labelled cells and nuclei (these need not represent cells nor nuclei). Each cell must be contiguous. Therefore, if you draw a new cells that overlaps an existing cell, they will be merged into one. A cell can contain zero, one or multiple nuclei that do not need to be contiguous. Each nucleus, however, can be associated with at most one cell. A nucleus does not need to be associated with a cell (and vice versa). For a cell and a nucleus to be associated, their boundaries must be at least partially overlapping. If you draw a new nucleus that overlaps an existing nucleus, they will be merged into one. 

Quick start
============
Please see the Dentist2 [homepage](https://github.com/arjunrajlaboratory/dentist2/) for instructions on how to stitch a tiled scan. If your data is tiled, please use the stitchingGUI before launching the D2IFGUI. 

If you would like to use Cellpose to segment nuclei or cells, please see instructions [below](#cellpose).

To launch the IF GUI, type the following into your MATLAB console:
```matlab
>>h = d2IF.launchD2IFGUI();
```
or if you're loading a pre-stitched scan:
```matlab
>>h = d2IF.launchD2IFGUI('preStitchedScan', 'path/to/scanFile.nd2');
```
When first launching the IF GUI, it may take several minutes for the software to stitch the scan, segment nuclei and cells, and quantify fluorescence. The processed data are automatically saved to your working directory and can be loaded more quickly if you need to close MATLAB and restart the GUI. In addition, if the GUI handle (h) is still in your workspace, you can relaunch the GUI by typing `>>h.relaunchGUI;` without having to reload the data.

As described in more detail [below](#d2IFGUI), use the IF GUI to segment boundaries of nuclei and cells and mask regions of your scan. When you are finished, you can save the nucleus, cell and mask coordinates to "\*\*\*boundairesIF.csv" and export the IF quantification to "IFquantTable.csv" by clicking on the save/export button. These tables will also be saved automatically when you close the GUI window.

**Annotated screenshot of IF GUI**

![IFGUI](https://github.com/arjunrajlaboratory/dentist2/blob/master/diagrams/D2IFGUI.png)

D2IFGUI
=======
Adding and deleting nuclei
--------------------------

Masking cells
-------------

Masking the image
-----------------

Cellpose
========

Troubleshooting
===============
* Problem: The cytoplasmic donut is too large. 
  * Possible Reason: By default, D2IF sets the cytoplasm radius at 20 pixels from the edge of the nucleus mask. 
  * Possible Solution: You can adjust the cytoplasm radius using the method changeCytoRadius in the d2IFController. For example, by typing `h.IFController.changeCytoRadius(5);` into your MATLAB console, you can set the cytoplasm radius to 5 pixels.

* Problem: My scan was acquired at 20X magnification and Dentist2 is doing a terrible job at masking nuclei. 
  * Possible Reason: D2IF effectively uses 3 parameters to mask nuclei: 1. the minimum nucleus area in pixels, 2. the sensitivity parameter for ![MATLAB's adaptive thresholding function] (https://www.mathworks.com/help/images/ref/adaptthresh.html) and 3. the radius of the strel disk used for smoothing the edges of nuclei. The default values for these parameters were selected based on scans acquired at 60X magnification. 
  * Possible Solution: You can adjust the minimum nucleus area, the adaptthresh sensitivity parameter, and the strel radius parameter using the adjustNucleiParameters method in the d2IFController. For example, by typing `h.d2IFController.adjustNucleiParameters(200, 'sensitivity', 0.2, 'strelRad', 5);` into your MATLAB console, you can set the minimum nucleus area to 200 pixels, the adaptthresh sensitivity to 0.2 and these strel disk radius to 5 (these values worked OK for 20X images of Calu-3 cells). Note that the DAPI signal intensity and contrast also affect nucleus masking but currently, Dentist2 does not include methods for adjusting these features. 
  * Possible Solution 2: I've found that ![Cellpose](https://github.com/MouseLand/cellpose) does a much better job at masking nuclei in lower mag images (e.g. 20X) than the adaptive thresholding algorithm uses in Dentist2. You can find detailed instructions for running Cellpose ![here](https://cellpose.readthedocs.io/en/latest/) and a tutorial based on my own experience in the [Cellpose](#cellpose) section above. 