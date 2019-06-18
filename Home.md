# Overview

Giani is a FIJI plugin for the routine analysis of 3D cell biology image data. Implemented specifically with batch-processing in mind, GIANI is designed to:
* [Read data sets in any format recognised by BioFormats](https://github.com/djpbarry/Giani/wiki/Supported-File-Formats)
* [Identify centres of nuclei using either TrackMate's blob detector, or simple grey-level thresholding](https://github.com/djpbarry/Giani/wiki/Estimating-the-centres-of-nuclei)
* Segment nuclei fully, using either [mcib3d](https://github.com/mcib3d/mcib3d-plugins) or [MorphoLibJ](https://github.com/ijpb/MorphoLibJ)
* Segment cells
* Explore results using [3D RoiManager](https://github.com/mcib3d/mcib3d-plugins/blob/master/src/main/java/mcib_plugins/tools/RoiManager3D_2.java)