# Overview

Giani is a FIJI plugin for the routine analysis of 3D cell biology image data. Implemented specifically with batch-processing in mind, GIANI is designed to:
* Read data sets in any format recognised by [BioFormats](https://github.com/openmicroscopy/bioformats)
* Identify centres of nuclei using either [TrackMate](https://github.com/fiji/TrackMate)'s blob detector, or simple grey-level thresholding
* Segment nuclei fully, using either [mcib3d](https://github.com/mcib3d/mcib3d-plugins) or [MorphoLibJ](https://github.com/ijpb/MorphoLibJ)
* Segment cells
* Explore results using [3D RoiManager](https://github.com/mcib3d/mcib3d-plugins/blob/master/src/main/java/mcib_plugins/tools/RoiManager3D_2.java)

# Installation

The easiest way to get the latest version of GIANI is from within FIJI. Run the FIJI updater by following the instructions [here](https://imagej.net/Following_an_update_site) and ensure that the following update sites are selected:
* CALM
* 3D ImageJ Suite
* Bio-Formats
* IJPB-plugins
* ImageScience

Updating FIJI in this manner will ensure that you always have the latest available version of GIANI.
directory.

# Design Philosophy

GIANI has been designed to batch analyse 3D datasets with minimal user interaction. In principle, all that is required to run an analysis is a set of parameters, which can be specified either via the user interface or within an XML file, and an input directory. Using several existing components distributed with FIJI, GIANI then executes a set pipeline, as illustrated below:

![](images/GIANIPhilosophy.PNG)