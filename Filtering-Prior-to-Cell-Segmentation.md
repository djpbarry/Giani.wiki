![Filtering for nuclear segmentation](images/GIANI_Filter_Cells.PNG)

Prior to cell segmentation, [as previously explained for nuclei](https://github.com/djpbarry/Giani/wiki/Filtering-Prior-to-Nuclear-Segmentation), it's a good idea to reduce noise in the input image. The channel specified by _Channel for Cell Segmentation_ will be [Gaussian filtered](https://en.wikipedia.org/wiki/Gaussian_blur) here, using the specified filter radii (standard deviations) in x, y and z. The output of this filtering operation will be used in the next step, the aim of which is compete segmentation of the cells.

When you are happy with the level of filtering applied, click next to proceed to the next step, cell segmentation.

***

**Proceed to [Complete Segmentation of Cells](https://github.com/djpbarry/Giani/wiki/Complete-Segmentation-of-Cells)**

**Go back to [Segmenting Cells](https://github.com/djpbarry/Giani/wiki/Segmenting-Cells)**