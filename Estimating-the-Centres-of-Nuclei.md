This is probably the most complicated panel presented by GIANI, but it's not quite as complex as it might first appear, as not all of the parameter fields will be active at once.

![GIANI Detect Nuclei Centres Panel](images/GIANI_Detect_Nuclei_Centres_Panel.PNG)

## Simple Nuclear Blob Detector

This actually uses [TrackMate](https://imagej.net/TrackMate)'s blob detector, which is based on [Laplacian-of-Gaussian](https://en.wikipedia.org/wiki/Blob_detection#The_Laplacian_of_Gaussian) detection. It is recommended that you try this option first, as it's fast and pretty universally applicable. It only requires the specification of two parameters:

* **Nuclear Radius for Simple Centroid Detection:** this is the approximate radius of the nuclei in microns.
* **Quality of Simple Nuclear Centroid Detections:** effectively a noise threshold - blobs detected with a strength below this tolerance value will be removed. Increasing this value will result in fewer blobs detected. An appropriate value for this threshold depends somewhat on the intensity range in the input image, although they are not directly related. Begin with a value of between 0 and 1 (which will very likely result in artefacts being detected) and increase until only nuclei are detected.

## Advanced Nuclear Blob Detector

If the simple detector fails (because, perhaps, your nuclei are different sizes), try this approach. The Advanced Detector uses a [Determinant-of-Hessian](https://en.wikipedia.org/wiki/Blob_detection#The_determinant_of_the_Hessian) approach to blob detection, based on the calculation of [Hessian eigenimages](https://github.com/imagescience/ImageScience/blob/master/src/main/java/imagescience/feature/Hessian.java) implemented by [ImageScience](https://github.com/imagescience) - this is similar to the detection employed by [MINS](https://doi.org/10.1016/j.stemcr.2014.01.010). However, bear in mind that because this detector is heavily based on local image gradients, which require a reasonable-sized neighbourhood over which to calculate them, it may fail to detect small objects.

The parameters are self-explanatory:

* **Minimum Nuclear Radius for Advanced Centroid Detection:** this is the approximate minimum radius of nuclei in microns.
* **Maximum Nuclear Radius for Advanced Centroid Detection:** this is the approximate maximum radius of nuclei in microns.
* **Radius Step Size for Advanced Nuclear Centroid Detection:** determines what sizes in between the minimum and maximum will be searched for. For example, if you specify a minimum size of 5 microns and a maximum size of 8 microns, with a step size of 1 micron, the detector will search for blobs 5, 6, 7 or 8 microns in size. It's recommended that you do not specify a large number of nuclear sizes to search for, as the advanced detector is computationally intensive.
* **Quality of Advanced Nuclear Centroid Detections:** similar to the threshold for the simple detector, this effectively a noise threshold.

## Preview The Detector

Regardless of which approach you have opted for, you can preview the result by clicking the _Preview_ button at the bottom of the panel.

![GIANI Detect Nuclei Centres Preview](images/GIANI_Detect_Nuclei_Centres_Preview.PNG)

When satisfied with the detection, click _Next_ to proceed to filtering for full nuclear segmentation.

***

**Proceed to [Filtering Prior to Nuclear Segmentation](https://github.com/djpbarry/Giani/wiki/Filtering-Prior-to-Nuclear-Segmentation)**

**Go back to [Detecting Nuclei](https://github.com/djpbarry/Giani/wiki/Detecting-Nuclei)**