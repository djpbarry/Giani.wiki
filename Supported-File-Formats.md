GIANI uses [Bio-Formats](https://www.openmicroscopy.org/bio-formats/) to read image data, so in theory, anything that can be read by Bio-Formats is suitable for analysis by GIANI. The input directory supplied to GIANI can contain a mixture of different file types, including multi-file image formats (a single image saved in multiple files) and/or multi-series formats (multiple images contained within a single file) - as long as the images are readable by Bio-Formats, they should be readable by GIANI.

However, it should be remembered that different file formats likely indicates data that was acquired on different systems and, therefore, exhibits different properties. It may therefore be challenging to specify a single set of analysis parameters for GIANI to successfully analyse such heterogeneous data. It is therefore recommended that input directories should consist of image data representing a single experiment, or, perhaps, a series of similar experiments, acquired on the same system.

***

**Proceed to [Design Philosophy](https://github.com/djpbarry/Giani/wiki/Design-Philosophy)**

**Go back to [Installation](https://github.com/djpbarry/Giani/wiki/Installation)**