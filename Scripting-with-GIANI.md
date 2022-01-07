If you wish to circumvent the use of GIANI's graphical interface, you can set properties and run GIANI using the ImageJ Macro language. Below is a simple example of a script, illustrating...
* How to get the full list of GIANI properties that can be manipulated using `Ext.getPropertyList()`
* How to load an existing properties file using `Ext.loadPropertiesFile()`
* How to change the value of different properties using `Ext.setProperty()`
* How to run GIANI using `Ext.run()`


```
inputDir = getDirectory("Select input");
outputDir = getDirectory("Select output");
propsFile = File.openDialog("Select GIANI properties file");

run("GIANI Macro Extensions");

props = split( Ext.getPropertyList(), ",");

Array.sort(props);

// Print all available properties
for(i=0; i<props.length; i++){
	print(i + ":" + props[i]);
}

// Load existing properties file
Ext.loadPropertiesFile(propsFile);

// Set input directory
Ext.setProperty(props[12], inputDir);

//Set output directory
Ext.setProperty(props[21], outputDir);

//Set filter radius for nuclear channel
Ext.setProperty(props[11], 2.0);

//Set threshold method for cell channel
Ext.setProperty(props[31], "Li");

//Run GIANI
Ext.run();
```


***

**Go back to [Running GIANI on a HPC Cluster](https://github.com/djpbarry/Giani/wiki/Running-GIANI-on-a-HPC-Cluster)**

**Proceed to [Extending GIANI](https://github.com/djpbarry/Giani/wiki/Extending-GIANI)**