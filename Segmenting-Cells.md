The approach to cell segmentation is very similar to that used for segmenting nuclei, the only difference being that the nuclei segmented in the previous step are now used as seeds for segmenting cells. The process proceeds as follows:

1. [Smooth image data to facilitate segmentation](https://github.com/djpbarry/Giani/wiki/Filtering-Prior-to-Cell-Segmentation)
2. [Segment cells using previously segmented nuclei as seeds](https://github.com/djpbarry/Giani/wiki/Complete-Segmentation-of-Cells)

NOTE: It is not explicitly necessary to have a separate channel containing a specific marker for cell volumes or boundaries. For example, the nuclear channel could be reused as the cell channel, in which case the resulting segmentations corresponding to nuclei and cells will be equivalent. GIANI is somewhat agnostic about the concept of a "cell" - what constitutes a cell is somewhat up to you!

***

**Proceed to [Filtering Prior to Cell Segmentation](https://github.com/djpbarry/Giani/wiki/Filtering-Prior-to-Cell-Segmentation)**

**Go back to [Segmenting Nuclei](https://github.com/djpbarry/Giani/wiki/Segmenting-Nuclei)**