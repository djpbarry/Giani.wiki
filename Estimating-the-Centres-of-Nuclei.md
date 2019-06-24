This is probably the most complicated panel presented by GIANI, but it's not quite as complex as it might first appear, as not all of the parameter fields will be active at once.

![GIANI Detect Nuclei Centres Panel](images/GIANI_Detect_Nuclei_Centres_Panel.PNG)

## Nuclear Blob Detector

This actually uses [TrackMate](https://imagej.net/TrackMate)'s blob detector. It is recommended that you try this option first, as it's fast and pretty universally applicable. It only requires the specification of two parameters:

* **Nuclear "Blob" Radius:** this is the approximate radius of the nuclei in microns.
* **Nuclear Blob Detection Threshold:** effectively a noise threshold - blobs detected with a strength below this tolerance value will be removed. Increasing this value will result in fewer blobs detected. An appropriate value for this threshold depends somewhat on the intensity range in the input image, although they are not directly related. 

## Nuclear EDM Maxima Detector

If the blob detector fails (because, perhaps, your nuclei are different sizes), try this approach. The EDM Maxima Detector first performs a grey-level thresholding of the selected dataset, using the thresholding algorithm specified in _Nuclear Threshold for EDM Detection_. The options available here are those built in to FIJI and a full description is available [here](https://imagej.net/Auto_Threshold).

The other two parameters are self-explanatory - specify approximate minimum and maximum sizes for the nuclei to be detected. GIANI then attempts to identify the centres of nuclei in two stages:

* Find local maxima in the [Euclidean Distance Map](https://en.wikipedia.org/wiki/Distance_transform) (EDM) that are at least _Nuclear Min Size for EDM Detection_ microns from the nearest background pixel
* Consolidate these detections by searching for those that are within _Nuclear Max Size for EDM Detection_ microns of each other - if the intensity between two such detections falls below that which was calculated to threshold the image, the two maxima are combined into a single detection, the location of which will be their midway point.

## Preview The Detector

Regardless of which approach you have opted for, you can preview the result by clicking the _Preview_ button at the bottom of the panel.

![GIANI Detect Nuclei Centres Preview](images/GIANI_Detect_Nuclei_Centres_Preview.PNG)

When satisfied with the detection, click _Next_ to proceed to filtering for full nuclear segmentation.

***

**Proceed to [Filtering Prior to Nuclear Segmentation](https://github.com/djpbarry/Giani/wiki/Filtering-Prior-to-Nuclear-Segmentation)**

**Go back to [Detecting Nuclei](https://github.com/djpbarry/Giani/wiki/Detecting-Nuclei)**