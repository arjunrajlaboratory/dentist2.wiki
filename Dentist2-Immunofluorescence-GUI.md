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

Next, launch the thresholding GUI by typing the following:
```matlab
>>h = d2IF.launchD2IFGUI();
```
or if you're loading a pre-stitched scan:
```matlab
>>h = d2IF.launchD2IFGUI('preStitchedScan', 'path/to/scanFile.nd2');
```
When first launching the IF GUI, it may take several minutes for the software to stitch the scan, segment nuclei and cells, and quantify fluorescence. The processed data are automatically saved to your working directory and can be loaded more quickly if you need to close MATLAB and restart the GUI. In addition, if the GUI handle (h) is still in your workspace, you can relaunch the GUI by typing `>>h.relaunchGUI;` without having to reload the data.

As described [below](#d2IFGUI), use the threshold GUI to adjust the spot intensity threshold and mask, add, or delete erroneous spots and cells. When you are finished, you can export the data into a summarized table of spots per cell ('spotsSummary.csv') by clicking on the export button. When you close the GUI window, data for all spot calls, nuclei and masks will be saved to 'spots.csv', 'nuclei.csv' and 'masks.csv', respectively. 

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