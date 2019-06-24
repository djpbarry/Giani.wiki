![Cell Segmentation Panel](images/GIANI_Segment_Cells_Panel.PNG)

This panel completes the cell segmentation process by watershed on the filtered image from the previous step, using the previously segmented nuclei as seeds. The _Threshold for Cells Segmentation_ determines the intensity threshold that will be used to segment all cells from background. The cells are segmented from each other using one of the two methods [previously described for segmentation of nuclei](https://github.com/djpbarry/Giani/wiki/Segmenting-Nuclei).

Clicking _Preview_ will calculate and display the resultant segmentation:

![Cell Segmentation Preview](images/GIANI_Segment_Cells_Preview.PNG)

If you wish, you can render the resultant segmentation using FIJI's in-built [3D viewer](https://imagej.net/3D_Viewer):

![Cell Segmentation 3D Preview](images/GIANI_Segment_Cells_Preview_3D.PNG)

***

**Proceed to [Making Measurements](https://github.com/djpbarry/Giani/wiki/Making-Measurements)**

**Go back to [Filtering Prior to Cell Segmentation](https://github.com/djpbarry/Giani/wiki/Filtering-Prior-to-Cell-Segmentation)**