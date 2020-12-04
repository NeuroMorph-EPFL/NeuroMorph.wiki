[**Parent-Child Tools**](#parent-child-tools)
An easy interface to show/hide/delete all children of an object and assign the parent of selected objects.

[**Bounding Boxes**](#bounding-boxes)
Creates tight bounding boxes of selected objects and exports their dimensions.

[**Quick Lengths**](#quick-lengths)
Export the lengths measured by the built-in Blender measure tool.

[**Object List**](#object-list)
Export a list of all objects in the scene, along with the names and counts of their child objects.

[**NeuroMorph Naming**](#neuromorph-naming)
An interface for naming objects according to a naming convention developed for neural structures.

[**Import Objects**](https://github.com/NeuroMorph-EPFL/NeuroMorph/wiki/Import-Objects)
Import object models from .obj files obtained through 3D image segmentation software into Blender.  
<br>



# Parent-Child Tools

An easy interface to show/hide/select/delete all children of an object and assign the parent of selected objects.

<p align="center">
<img src="https://github.com/NeuroMorph-EPFL/Images_for_Documentation/blob/main/Images/parentchildtools.png" />
</p>

* **Show Children**:  Make visible all children of active object.

* **Hide Children**:  Make invisible all children of active object.

* **Select Children**:  Select all children of active object.

* **Delete Children**:  Delete all children of active object.  Note: parent object must be visible.

* **Assign Parent Object**:  Assigns all selected objects to be children of the object chosen from the drop-down menu.
<br>


# Bounding Boxes

<p align="center">
<img align="top" src="https://github.com/NeuroMorph-EPFL/Images_for_Documentation/blob/main/Images/bounding_box_panel.png" />
<img align="top" height="200px" src="https://github.com/NeuroMorph-EPFL/Images_for_Documentation/blob/main/Images/bb_mitos.png" />
</p>

Creates minimum bounding boxes for selected objects, and exports their dimensions.  

*Note: The tool provides tight bounding boxes for all objects that are physically distinct in space.  However, if some input objects overlap (as can be the case for example when importing a large collection mitochondria), those objects whose geometries intersect in space will be contained within a single bounding box.  Users can fix this by editing the meshes beforehand so that the objects are physically separated.*  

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

<p align="center">
<img align="top" src="https://github.com/NeuroMorph-EPFL/Images_for_Documentation/blob/main/Images/quick_length_panel.png" />
<img align="top" height="400px" src="https://github.com/NeuroMorph-EPFL/Images_for_Documentation/blob/main/Images/quick_lengths_screenshot.png" />
</p>

Blender provides a tool to quickly measure lengths, it is the button seen in the bottom left of the screenshot above.  Using this tool, simply click and drag the cursor from one end of the object to be measured to the other, and release the mouse.  

Clicking on **Export Lengths** in the Quick Lengths panel will export these measurements to a csv file.  The length and endpoints of the measurements will be exported.  If a measurement is further divided, these divisions will be ignored.  
<br>


# Object List

<p align="center">
<img align="top" src="https://github.com/NeuroMorph-EPFL/Images_for_Documentation/blob/main/Images/export_obj_list_panel.png" />
</p>

Export a csv file that lists all objects in the scene as columns, with the names and counts of their child objects as rows.  For example, if an object has 200 child objects all named *vesicle.xx*, the file will list "vesicle" with a count of 200.  The tool only processes on the first level of the object hierarchy, so if a child object itself has children, these will not be counted.  
<br>


# NeuroMorph Naming

<p align="center">
<img src="https://github.com/NeuroMorph-EPFL/Images_for_Documentation/blob/main/Images/naming.png" />
</p>

Previously part of the deprecated NeuroMorph Measurement Tools, provides an optional interface for naming objects according to a naming convention developed for neural structures that depends on the object type and numerical index. The object type options are:

* "other":  gives the user the option to assign a custom name to the mesh by entering it in the box provided.

* "Axon":  has a numerical index and a type (excitatory, inhibitory, unknown, N/A).

* "Dendrite":  has a numerical index.

* "Spine":  has a numerical index.

* "Bouton":  has a numerical index.

* "Synapse":  depends on the identity of the dendrite and the axon it connects, and also the identity of the dendritic spine and axonal bouton. For example, the name of an inhibitory synapse connecting spine 4 of dendrite 14 and bouton 2 of axon 23 will be syn_d14s4a23b2_I.

* **Update Object Name**:  Changes name of currently selected object to abide by the naming convention.
