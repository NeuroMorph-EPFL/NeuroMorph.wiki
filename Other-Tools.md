***For Blender:***  
[**Parent-Child Tools**](#parent-child-tools)
An easy interface to show/hide/delete all children of an object and assign the parent of selected objects.

[**Bounding Boxes**](#bounding-boxes)
Creates tight bounding boxes of selected objects and exports their dimensions.

[**Quick Lengths**](#quick-lengths)
*Documentation coming soon.*

[**Object List**](#quick-lengths)
*Documentation coming soon.*

[**NeuroMorph Naming**](#neuromorph-naming)
An interface for naming objects according to a naming convention developed for neural structures.

[**Import Objects**](https://github.com/NeuroMorph-EPFL/NeuroMorph/wiki/Import-Objects)
Import object models from .obj files obtained through 3D image segmentation software into Blender.  
<br>

***For Fiji:***  
[**Fiji Area Lists Export**](#fiji-area-lists-export)
Script for Fiji to export TrakEM2 area lists as Wavefront (.obj) files and optionally view in 3D.

[**Generate 3D Image Stacks**](#generate-3d-image-stacks)
Macro for Fiji to creates image stacks in the X and Y dimensions, given an original image stack.

***For IMOD:***  
[**IMOD to Blender**](#imod-to-blender)
A pipeline for importing IMOD meshes into Blender.
<br><br>



# Parent-Child Tools

An easy interface to show/hide/select/delete all children of an object and assign the parent of selected objects.

<p align="center">
<img src="https://github.com/NeuroMorph-EPFL/NeuroMorph/blob/master/Images/parentchildtools.png" />
</p>

* **Show Children**:  Make visible all children of active object.

* **Hide Children**:  Make invisible all children of active object.

* **Select Children**:  Select all children of active object.

* **Delete Children**:  Delete all children of active object.  Note: parent object must be visible.

* **Assign Parent Object**:  Assigns all selected objects to be children of the object chosen from the drop-down menu.
<br>


# Bounding Boxes

<p align="center">
<img align="top" src="https://github.com/NeuroMorph-EPFL/NeuroMorph/blob/master/Images/bounding_box_panel.png" />
<img align="top" height="200px" src="https://github.com/NeuroMorph-EPFL/NeuroMorph/blob/master/Images/bb_mitos.png" />
</p>

Creates minimum bounding boxes for selected objects, and exports their dimensions.
* **Input**:  one selected object, which can be any of the following:
  * A single object
  * An object with many children:  the tool will find the bounding boxes of all the children, and ignore the parent.
  * An object that consists of several distinct joined objects: the tool will first separate the object into its distinct parts, and find the bounding boxes of each distinct part.
* **Output**: 
  * A new scene object called BBox_(input_object_name)_parent, containing all the bounding box objects as children.  They will be named in correspondence with the object they enclose.
  * If the input object consisted of several distinct joined object, then a new scene object will be created to hold the separated sub-objects as children.
  * A .csv file will be exported to the location defined by the user in the tool.  This file will contain the maximum, middle, and minimum lengths of each bounding box.  In order to help detect long objects, the tool also provides two further measurements:
    * The ratio of the maximum length to the average value of the middle and minimum lengths.
    * The volume of the mesh contained inside the bounding box.  This value is only meaningful if the mesh is clean (that is, a "manifold", non-self-intersecting water-tight object); more information about cleaning meshes can be found [here](https://github.com/NeuroMorph-EPFL/NeuroMorph/wiki/Centerlines-and-Cross-Sections#clean-mesh-for-processing).
<br>


# Quick Lengths

*Documentation coming soon.*  
<br>


# Object List

*Documentation coming soon.*  
<br>


# NeuroMorph Naming

<p align="center">
<img src="https://github.com/NeuroMorph-EPFL/NeuroMorph/blob/master/Images/naming.png" />
</p>

Previously part of the deprecated NeuroMorph Measurement Tools, provides an optional interface for naming objects according to a naming convention developed for neural structures that depends on the object type and numerical index. The object type options are:

* "other":  gives the user the option to assign a custom name to the mesh by entering it in the box provided.

* "Axon":  has a numerical index and a type (excitatory, inhibitory, unknown, N/A).

* "Dendrite":  has a numerical index.

* "Spine":  has a numerical index.

* "Bouton":  has a numerical index.

* "Synapse":  depends on the identity of the dendrite and the axon it connects, and also the identity of the dendritic spine and axonal bouton. For example, the name of an inhibitory synapse connecting spine 4 of dendrite 14 and bouton 2 of axon 23 will be syn_d14s4a23b2_I.

* **Update Object Name**:  Changes name of currently selected object to abide by the naming convention.
<br>


# Fiji Area Lists Export

Script for [Fiji](https://fiji.sc/) to export TrakEM2 area lists as Wavefront (.obj) files. Optionally will display all 3D objects in Meshlab or OBJ Viewer automatically upon export, for efficient inspection. This script is meant to replace the functionality of the old 3D Viewer, and is an extension of the script to generate 3D meshes found [here](https://imagej.net/TrakEM2_Scripting).

[Meshlab](http://www.meshlab.net/#download) or [OBJ Viewer](http://timmaxwell.org/pages/objviewer/index.html) must already be installed in order for the automatic display to work.

* In Fiji, go to File - Open and navigate to the Fiji_script_export_area_list_to_obj.py script file.  
* With TrakEM2 open, in the "Z space" tab, select the area lists you want to export.  
* In the text of the script itself, define:
  * **resample**: the sampling resolution.  When this is low (eg 1.0), the computation time can be very slow.  We recommend that you start with a value like 3 or 10.  
  * **filepath**: the folder where you would like the exported .obj files to be saved.  
  * If you would like the 3D objects to be viewed automatically in Meshlab or in OBJ Viewer once they are created, define **open_in_meshlab** or **open_in_OBJ_Viewer** to be "yes" or "no", and also define **my_operating_system**.  This option is currently only available for "mac" or "linux".  
* Click "Run" under the script.  Depending on the sampling resolution and the number and size of objects being exported, this may take a couple minutes.

<p align="center">
<img src="https://github.com/NeuroMorph-EPFL/NeuroMorph/blob/master/Images/fiji_obj_export_screenshot.png" />
</p>
<br>


# Generate 3D Image Stacks

Macro for [Fiji](https://fiji.sc/) that creates image stacks in the X and Y dimensions, given an original image stack (which we define to be stacked in the Z dimension).  
*Contributed by Tom Boissonnet*

<p align="center">
<img height="300px" src="https://github.com/NeuroMorph-EPFL/NeuroMorph/blob/master/Images/3D_images.png" />
</p>

To use:  
* Open the original image stack in Fiji (*File - Import - Image Sequence*)  
* Open the Generate_3D_image_stacks.ijm macro file in Fiji  
* Click "Run"  
* Choose the desired location of the new image stack folders  
* Confirm the voxel dimensions from the original imaging procedure  
<br>



# IMOD to Blender

These instructions describe how to move an [IMOD](http://bio3d.colorado.edu/imod/) model into Blender for use with NeuroMorph tools.  
*Contributed by Tom Boissonnet*

* In IMOD, set the pixel scales.
  * ex: if 10nm in X,Y and 16nm in Z -> X:1  Y:1  Z:1.6

* These three steps generate an .obj file from your IMOD mesh, and must be executed in the same console you usually use to launch IMOD.

  * Move to the directory where your imod project is located:  
    ```cd c:\MyFolders\NotSameAsYou\imodProject\```

  * Execute the following command to generate the mesh of your model.  WARNING: It modifies the way your model is represented in IMOD. Save a copy of the original project.  Documentation [here](http://bio3d.colorado.edu/imod/doc/man/imodmesh.html).  
    ```imodmesh.exe nameOfMyModel.imod```

  * Execute the following command to export the IMOD model into obj files (importable with NeuroMorphTools).  Documentation [here](http://bio3d.colorado.edu/imod/doc/man/imod2obj.html).  
    ```imod2obj.exe nameOfMyModel.imod newObjFileName.obj```

* The imported .obj file will be mirrored in the Y axis in Blender. This can be corrected using the python script **correct_Y_mirroring.py** (provided on the NeuroMorph github page), which should be placed in the same directory as the .obj file.

  * Ensure python is installed on your machine (should be the case if you are running Blender).
  * Determine the height of your image stack in pixels, and divide by 2 to obtain the Y axis value for mirroring, ex: 450 pixels.
  * Execute the following command in the console from the same directory of the .obj file, where 
    * objFileName.obj is the exported IMOD file to transform
    * resultFile.obj is the corrected file to use in Blender
    * 450 is your calculated Y axis value for mirroring.  
    ```python correct_Y_mirroring.py objFileName.obj resultFile.obj 450```
