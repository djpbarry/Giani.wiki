If a valid directory is specified, the _Preview File_ drop-down menu will become active:

![GIANI Select Input Preview File](images/GIANI_Select_Input_Preview_File.PNG)

The file selected here will be used to preview the results of analysis parameters specified in subsequent steps. Selecting a file from this drop-down will cause it to be initialised. This means that, in the background, [Bio-Formats](https://www.openmicroscopy.org/bio-formats/) is reading the file's metadata - this can take some time for larger datasets, so be patient!

Once initialised, you should see the _Preview Series_ and _Preview Channel_ drop-downs become active. If the selected _Preview File_ only contains a single dataset, then the only available series will be '0'. However, it is not uncommon for microscopy image files to contain multiple data sets, or "series". If the specified file contains multiple series, you can specify which you want to use as the preview series here:

![GIANI Select Input Preview Series](images/GIANI_Select_Input_Preview_Series.PNG)

If you wish, you can at this point preview specific channels within the selected dataset:

![GIANI Select Input Preview Channel](images/GIANI_Select_Input_Preview_Channel.PNG)

When you are happy with the preview data set you have selected, you can click next to proceed with the specification of analysis parameters.

***

**Proceed to [Loading a Parameter File](https://github.com/djpbarry/Giani/wiki/Loading-a-Parameter-File)**

**Go back to [Selecting the Input Files](https://github.com/djpbarry/Giani/wiki/Selecting-the-Input-Files)**