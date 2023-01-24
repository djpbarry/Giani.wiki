# Overview

This step aims to identify the approximate centres of each of the nuclei. These will be used in a subsequent step to "seed" the complete segmentation of the nuclei, so it's critical that the correct number of nuclei is identified. There are four different methods available to perform this step. The output of each is slightly different, but the aim of each is the same - correctly identify the approximate location of each nucleus in the image. The exception is StarDist, which outputs a complete segmentation of the nuclei, rather than just the centres.

![GIANI Detect Nuclei Centres Panel](https://raw.githubusercontent.com/wiki/djpbarry/Giani/images/GIANI_Detect_Nuclei_Centres_Panel.PNG)

# Simple Nuclear Blob Detector

This uses [TrackMate](https://imagej.net/TrackMate)'s blob detector, which is based on [Laplacian-of-Gaussian](https://en.wikipedia.org/wiki/Blob_detection#The_Laplacian_of_Gaussian) detection. It is recommended that you try this option first, as it's fast and pretty universally applicable.

## Parameters

* **Nuclear Radius for Simple Centroid Detection:** this is the approximate radius of the nuclei in microns.
* **Quality of Simple Nuclear Centroid Detections:** effectively a noise threshold - blobs detected with a strength below this tolerance value will be removed. Increasing this value will result in fewer blobs detected. An appropriate value for this threshold depends somewhat on the intensity range in the input image, although they are not directly related. Begin with a value of between 0 and 1 (which will very likely result in artefacts being detected) and increase until only nuclei are detected.

## Preview Output

The detected nuclei are circled in yellow - the centres of the circles should correspond approximately with the centres of the nuclei. If there are multiple yellow circles per nucleus, try increasing the Nuclear Radius parameter. If the yellow circles are large and encompass multiple nuclei, try decreasing the Nuclear Radius parameter.

![GIANI Detect Nuclei Centres Preview](https://raw.githubusercontent.com/wiki/djpbarry/Giani/images/GIANI_Detect_Nuclei_Centres_Preview.PNG)

# Advanced Nuclear Blob Detector

If the simple detector fails (because, perhaps, your nuclei are different sizes), try this approach. The Advanced Detector uses a [Determinant-of-Hessian](https://en.wikipedia.org/wiki/Blob_detection#The_determinant_of_the_Hessian) approach to blob detection, based on the calculation of [Hessian eigenimages](https://github.com/imagescience/ImageScience/blob/master/src/main/java/imagescience/feature/Hessian.java) implemented by [ImageScience](https://github.com/imagescience) - this is similar to the detection employed by [MINS](https://doi.org/10.1016/j.stemcr.2014.01.010). However, bear in mind that because this detector is heavily based on local image gradients, which require a reasonable-sized neighbourhood over which to calculate them, it may fail to detect small objects.

## Parameters

* **Minimum Nuclear Radius for Advanced Centroid Detection:** this is the approximate minimum radius of nuclei in microns.
* **Quality of Advanced Nuclear Centroid Detections:** similar to the threshold for the simple detector, this is effectively a noise threshold. In theory, it can be set to zero, but in practice, a small non-zero value (0.001 - 0.01) is needed to remove spurious background detections.

## Preview Output

The detected regions are outlined in red, with the centres of these regions circled in yellow - there should be one yellow circle per nucleus. It doesn't matter if the red outline does not encompass the entire nuclei - the full segmentation will be completed in a subsequent step. Try varying the Nuclear Radius parameter if too many or too few yellow circles are detected per nucleus.

![GIANI Detect Nuclei Centres Preview](https://raw.githubusercontent.com/wiki/djpbarry/Giani/images/GIANI_Detect_Nuclei_Centres_Advanced_Preview.PNG)

When satisfied with the detection, click _Next_ to proceed to filtering for full nuclear segmentation.

***

**Proceed to [Filtering Prior to Nuclear Segmentation](https://github.com/djpbarry/Giani/wiki/Filtering-Prior-to-Nuclear-Segmentation)**

**Go back to [Detecting Nuclei](https://github.com/djpbarry/Giani/wiki/Detecting-Nuclei)**