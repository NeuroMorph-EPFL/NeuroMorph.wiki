The [**3D Drawing**](#navigating-with-the-image-stack-ladder) module allows the user to scroll through images stacks in all 3 dimensions, quickly measure segment lengths, place spherical markers (vesicles) on images in 3D, and draw curves on images that can be constructed into both open surfaces (synapses) and closed surfaces (mitochondria) in 3D. Open surfaces with holes can also be constructed.

The [**Retrieve Object from Image**](#retrieve-object-from-image) module is an additional tool to aid in scene exploration and connectivity analysis when there are many hidden objects in the scene.

<p align="center">
<img align="top" height="200px" src="https://github.com/NeuroMorph-EPFL/Images_for_Documentation/blob/main/Images/annotations.png" />  
<img align="top" src="https://github.com/NeuroMorph-EPFL/Images_for_Documentation/blob/main/Images/3D_drawing_panel.png" /> 
</p>
<br>


## Navigating with the Image Stack Ladder

This tool allows the user to load, scroll through, and draw on images in 3D image stacks.  A standard image stack (images in the X-Y plane are stacked in the Z dimension) must always be loaded; X- and Y- stacks can optionally also be used.  The tool will create a red "Image Stack Ladder" object, which is a column the height of the image stack, with a vertex in the ladder for every image plane.  This object allows the user to navigate through the images by clicking on any vertex and displaying the image at that point.  Once an image is loaded, the stack can be scrolled through with the mouse scroll wheel.

<p align="center">
<img height="250px" src="https://github.com/NeuroMorph-EPFL/Images_for_Documentation/blob/main/Images/ISL1.png" /> <img height="250px" src="https://github.com/NeuroMorph-EPFL/Images_for_Documentation/blob/main/Images/ISL2.png" /> 
</p>
<br>


## Display Images from an Image Stack

**Note:**  Images will only be displayed when Blender's *Viewport Shading* is set to "Material Preview" or "Render Preview", which can be set in the upper right corner of the 3D Viewport.  We recommend to use NeuroMorph in the "Material Preview" mode.

<p align="center">
<img src="https://github.com/NeuroMorph-EPFL/Images_for_Documentation/blob/main/Images/viewport_shading_circled.png" /> 
</p>


* **Image Stack Dimensions (microns)**: The x-, y-, and z-dimensions of the original image stack used to obtain the mesh objects, in microns. (Must be consistent with the imported meshes, else the images will display incorrectly.)

* **Source Z**: Click to navigate to the folder containing the images of the original image stack (the Z-dimension).
  * Optionally, also add image stacks in the X- and/or Y- dimensions, to be able to visualize images in all 3 dimensions.
  * The X and Y image stacks can be generated using the provided [Generate 3D Image Stacks](https://github.com/NeuroMorph-EPFL/NeuroMorph/wiki/Other-Tools#generate-3d-image-stacks) macro for [Fiji](https://fiji.sc/).

* **Show Image at Vertex**:  Displays image plane(s) from stack at the location of highlighted mesh point (in Edit mode), either from the Image Stack Ladder or from any scene object.  Can display multiple images at once.  (It is not recommended to click this button with more than just a few points selected.)
  * Check the **Center to Image** box to center the view to the new image.

* **Scroll Through Image Stack**:  With one image selected, use the mouse scroll wheel to scroll through the image stack and have the images displayed at their proper locations superimposed on the mesh objects.  (Shortcut: *ctrl-x*)
  * It is possible to measure, add markers, and draw on images from scroll mode (see below).
  * Optionally, scroll through the image stack faster by pressing shift while scrolling, moving the image by the **shift step** instead of 1.

<br>


## Measure Segments from Scroll Mode

Quickly measure lengths on a single image or across many images in the image stack.

* From scroll mode, **press P** to mark one end of the segment, and P again to mark the other end.  The endpoints can be on the same image or on different images in the stack.

* A segment object will be created, and its length will be displayed in the NeuroMorph panel.

* The segment objects will be created as children of a "SegmentParent" object in the Scene Outliner.  Clicking on a segment will display its length in the NeuroMorph panel.

* Segment lengths can be exported by clicking **Export Segments Lengths**.

<p align="center">
<img height="200px" src="https://github.com/NeuroMorph-EPFL/Images_for_Documentation/blob/main/Images/segment_measure1.png" /> <img height="200px" src="https://github.com/NeuroMorph-EPFL/Images_for_Documentation/blob/main/Images/segment_measure2.png" /> 
</p>
<br>



## Mark Points on Images

Place spheres of any size on images with a single click.

* **Marker Prefix**:  Default name given to spherical marker objects.

* **Add Marker**:  Add a spherical marker to the scene at the cursor location on the selected image.
  * Adjust radius by setting **marker radius (microns)**.
  * Shortcut: *alt-m*, works from scroll mode.

* **Coarse Markers**:  Create coarse marker spheres that use fewer vertices; keep this checked for scenes with many markers.

<p align="center">
<img height="250px" src="https://github.com/NeuroMorph-EPFL/Images_for_Documentation/blob/main/Images/marking_vesicles1.png" /> <img height="250px" src="https://github.com/NeuroMorph-EPFL/Images_for_Documentation/blob/main/Images/marking_vesicles2.png" /> 
</p>
<br>


## Draw Surfaces on Images

Draw curves on an image, combine several curves into a surface.

* **Surface Prefix**:  Default name given to surface objects.

* **Draw Object Outline**:  Draw curve on image surface using Blender's grease pencil.
  * Shortcut: *ctrl-d*
  * From scroll mode both *ctrl-d* and simply *d* will work.

<p align="center">
<img height="250px" src="https://github.com/NeuroMorph-EPFL/Images_for_Documentation/blob/main/Images/Gp_drawing.png" />
</p>

* **Use This Curve**:  Once you are satisfied with the drawn curve, click to convert drawn curve to Blender mesh object curve.
  * Shortcut:  *ctrl-shift-d* 
  * From scroll mode, this happens automatically as soon as you release the mouse click after drawing a curve.

<p align="center">
<img height="250px" src="https://github.com/NeuroMorph-EPFL/Images_for_Documentation/blob/main/Images/Gp1.png" />
</p>

* **Drawing Precision**:  Adjust number of points to use when creating curves and surfaces (points per image length, eg 500).  For large images, this value must be increased.

* **Closed Curve**:  Check this box if you are drawing closed tube-like surfaces.  Note that this add-on cannot handle branching.

* **Construct Mesh Surface from Curves**:  Select several mesh curves, then click this button to combine them into a single smooth mesh surface.  For a smoother surface, use more individual curves.

<p align="center">
<img height="250px" src="https://github.com/NeuroMorph-EPFL/Images_for_Documentation/blob/main/Images/Gp2.png" /> <img height="250px" src="https://github.com/NeuroMorph-EPFL/Images_for_Documentation/blob/main/Images/Gp3.png" />
</p>
<br>


## Surfaces with Holes 

* The 2D surface construction tool is able to handle any number of holes in the surface mesh.

* To "draw" a hole, simply draw the surface curves that are on either side of the hole, leaving a gap where the hole should be.  Both sides of the hole must be drawn on the same image slice, otherwise the tool will not recognize the two curves as being on either side of a single hole.  

* Select all curves and click **Construct Mesh Surface from Curves** as before. 

<p align="center">
<img height="250px" src="https://github.com/NeuroMorph-EPFL/Images_for_Documentation/blob/main/Images/Hole1.png" /> <img height="250px" src="https://github.com/NeuroMorph-EPFL/Images_for_Documentation/blob/main/Images/Hole2.png" />
</p>
<br>


## Closed Surfaces (Tubes)

* It is also possible to draw and construct closed tubular surfaces such as mitochondria.  Check the **Closed Curve** check box before drawing.

* After a tubular mesh surface is constructed from its curves, the ends of the tube will be open.  To close off these ends, click **Close Open Tube**.

* The tool cannot handle branching tubes at this time.

<p align="center">
<img height="150px" src="https://github.com/NeuroMorph-EPFL/Images_for_Documentation/blob/main/Images/mito_curves.png" /> <img height="150px" src="https://github.com/NeuroMorph-EPFL/Images_for_Documentation/blob/main/Images/mito_surface.png" />
</p>
<br>


## Mesh Transparency and Color

* **Add Transparency**:  Define transparency and color of selected object.  Provides alpha (transparency) and color boxes for user input.

* **Delete Transparency**:  Removes transparency of selected object.

*Notes:*
* *The color material created from the Add Transparency button will be visible in all Viewport Shading modes. As [described above](https://github.com/NeuroMorph-EPFL/NeuroMorph/wiki/3D-Drawing#display-images-from-an-image-stack), we recommend using the "Material Preview" mode with all NeuroMorph tools.*
* *This tool can be used to update old color materials to Blender 2.8, or to extend colors to other material shading modes.*

<br>
<br>



# Retrieve Object from Image

Select a grid point on an image and make visible any objects in the scene that contain that point.

<p align="center">
<img src="https://github.com/NeuroMorph-EPFL/Images_for_Documentation/blob/main/Images/retrieve_object_panel.png" /> 
</p>

*Note: this addon is found in the "Other Tools" folder, but it is intended to be used with the images loaded from the NeuroMorph 3D Drawing tool.*

* **Display Grid**:  Overlays a grid of **nx** by **ny** points on the active image.  (For images from the X or Y image stacks, **nz** is also used.)

* **Display Object at Selected Vertex**:  Select one or several grid points (from Edit mode), then click this button.  This will make visible all objects in the scene that contain the currently selected grid point(s).  (It is not recommended to click this button with the entire grid highlighted.)

<p align="center">
<img height="270px" src="https://github.com/NeuroMorph-EPFL/Images_for_Documentation/blob/main/Images/Imagegrid_highlighted.png" /> <img height="270px" src="https://github.com/NeuroMorph-EPFL/Images_for_Documentation/blob/main/Images/Objectretrieved.png" />
</p>

* **Show Name**:  Display the name of currently selected object.

* **Hide All Names**:  Hide all displayed names.
