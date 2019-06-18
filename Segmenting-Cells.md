The approach to cell segmentation is very similar to that used for segmenting nuclei, the only difference being that the nuclei segmented in the previous step are now used as seeds for segmenting cells. The process proceeds as follows:

1. Smooth image data to facilitate segmentation
2. Segment cells using previously segmented nuclei as seeds