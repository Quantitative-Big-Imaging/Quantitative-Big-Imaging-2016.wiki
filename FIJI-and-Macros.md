# Overview
FIJI is very useful for interactive/exploratory analysis since you see immediately the results and you can test a variety of different plugins, filters, analyses very easily. There are hundreds of possible plugins to test and play around with and it is definitely worth-while to explore the images provided, or your own to figure out how each one works.

# Install FIJI and Plugins
For this exercise you will need to enhance the set of tools KNIME has access to using the plugins built into FIJI. Follow the instructions [here](https://github.com/kmader/Quantitative-Big-Imaging-2015/wiki/KNIME-Setup#installing-fiji-plugins-imagej1-macro) for installing FIJI and setting the KNIME ImageJ1 Macro to find it's plugin folder


# Recording Macros
[Recording Marco's Movie](http://people.ee.ethz.ch/~maderk/videos/WorkflowWritingMacros.swf)

- ImageJ provides a powerful macro language, [API](http://rsbweb.nih.gov/ij/developer/macro/macros.html)
- macro-recording feature that allows you to record operations and apply the same steps in a folder full of ￼￼￼images
- not all features are supported so be careful

1. You can run a Macro again by going to _New_ -> _Script_, pasting the code in
1. Set the _Language_ -> to _ImageJ Macro_
1. _Run_

## Creating a Scripted Analysis

[Starting Macro Movie](http://people.ee.ethz.ch/~maderk/videos/CreateMacro.ogv)
So we have a macro which runs once, how can we modify it to perform a Parameter Sweep Analysis?
- Using the [loops](http://rsbweb.nih.gov/ij/developer/macro/macros.html#loops) inside the ImageJ API.
- Make sure you save each file with a different name
- Make sure you select the image window before doing any additional processing

```{javascript}
for (threshold=90; threshold<110; threshold++) {
      selectWindow("blobs.gif");
      setThreshold(threshold, 255);
      run("3D Objects Counter", "threshold="+threshold+" slice=0 min.=1 max.=65024 statistics");
      outFileName=getDirectory("home")+File.separator+"blob_analysis_th_"+threshold+".txt";
      print("Saving Results as:"+outFileName);
      saveAs("Results", outFileName);
}
```

## Create a new Macro
Use [these](https://gist.github.com/kmader/cc8bf9fa2e0a50b65909) starting macros and scripts 

1. Plugins -> New -> Macro
2. Language ->  ImageJ Macro
3. Type or paste code in and run

## Special FIJI Plugins in KNIME
### Thickness Analysis
To use the Local Thickness Analysis create a new 'ImageJ Macro' node, add 'Pure Code' and paste the following text 

```{imagej}
run("Local Thickness (complete process)", "threshold=1");
run("32-bit");
minVal=0.0;
maxVal=256.0;
binCount=512;
counts=newArray(binCount);
for(curslice=1;curslice<=nSlices();curslice++) {
 setSlice(curslice);
 getHistogram(values, slicecounts, binCount, minVal,maxVal);
 for (row=0; row<binCount; row++) {
   counts[row]+=slicecounts[row];
 }
}

for (row=0; row<binCount; row++) { 
       setResult("Diameter", row, row*(maxVal-minVal)/binCount+minVal); 
       setResult("Count", row, counts[row]); 
 } 
 updateResults(); 
```

### 3D Object Counter
To use the 3D Object counter create a new 'ImageJ Macro' node, add 'Pure Code' and paste the following text 

```{imagej}
run("3D OC Options", "volume surface nb_of_obj._voxels nb_of_surf._voxels integrated_density mean_gray_value std_dev_gray_value median_gray_value minimum_gray_value maximum_gray_value centroid mean_distance_to_surface std_dev_distance_to_surface median_distance_to_surface centre_of_mass bounding_box dots_size=5 font_size=10 show_numbers white_numbers redirect_to=none");
run("3D Objects Counter", "threshold=0 slice=0 min.=0 max.=160000 surfaces statistics summary");
```

The results come out in the table port (the bottom one), if you place in multiple images (rows), the output will all be concatenated together. Use the 'Chunk Loop' node to process them one by one.


# Using Macro's in Matlab with MIJI
[MIJ](http://bigwww.epfl.ch/sage/soft/mij/) offers the ability to use FIJI plugins within Matlab as well. The basic [functions](http://bigwww.epfl.ch/sage/soft/mij/doc/index.html) handle moving images back and forth between ImageJ and Matlab, but using plugins and commands is straight-forward as well.

## Macros to MIJI
For many commands, the results from macro recording can be directly used in Matlab/MIJI by making the following changes

1. add  ```MIJ.``` before the command
1. Replace the character " with ' 

```{imagej}
run("Compute Curvatures", "compute sigma=0.5000 use order");
```
- Becomes
```{matlab}
MIJ.run('Compute Curvatures', 'compute sigma=0.5000 use order');
```


