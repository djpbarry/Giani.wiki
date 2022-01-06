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