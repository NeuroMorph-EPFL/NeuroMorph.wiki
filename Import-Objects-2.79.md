This module is used to import one or many object models from .obj files obtained through 3D image segmentation software (e.g. [TrakEM2](www.ini.uzh.ch/~acardona/trakem2.html) or [ilastik](www.ilastik.org)) into Blender.

See the [**Presetting Measurement Units from TrakEM2 and ilastik**](#presetting-measurement-units-from-trakem2-and-ilastik) section below for information specific to these software tools.

The import procedure allows the objects to be remeshed and rescaled according to user needs.  Remeshing can smooth and downsample an input mesh, making it more manageable for real-time operations.  The rescaling ensures that the Blender units corresponds to the correct measurement scale, which in the intended application is usually microns.

The use of this module is not required to use the rest of the NeuroMorph toolkit.  However, its use ensures appropriate mesh scaling which is important for obtaining measurements in the correct units and for correctly overlying images from the original image stack onto the imported mesh objects.  
<br>


## Interface Overview

The script inserts a panel called "Import Objects" into the Scene context of the Properties panel at the bottom right of the Blender interface.  The user is then able to define settings appropriate for the specific .obj files to be imported.

<p align="center">
<img height="500px" src="https://github.com/NeuroMorph-EPFL/NeuroMorph/blob/master/Images/importing_panel_location_2.79.png" />  
</p>

* **Use Remesh**:  Apply Blender's remesh modifier to the objects on import.  (If unselected, no changes will be made to the objects on import.)

* **Smooth Shading**:  Smooth the output faces (recommended).

* **Finalize Remesh**:  Apply the remesh modifier without first allowing the user to inspect and adjust the output.  Recommended to leave unchecked when first testing import options.  If left unchecked, the user must go to the "Modifiers" context tab (the one with the wrench logo) after the initial import to adjust and finalize the remesh operation.

* **Remesh Resolution**:  Controls the "octree depth" parameter, which sets the resolution of the meshes.  Small values lower the number of polygons defining the mesh surfaces, higher values generate denser meshes by better preserving the object shape details and increasing memory allocation.

<p align="center">
<img src="https://github.com/NeuroMorph-EPFL/NeuroMorph/blob/master/Images/Octree_varying_depths.png" /> 
</p>

* **Scale (microns per pixel)**:  Each mesh will be rescaled according to this scale factor, so that Blender units are equivalent to microns, if applicable.  This is relevant if segmentation software such as ilastik or Fiji has been used to generate the mesh objects.

* **Import Object(s)**:  Navigate to the appropriate folder and select one or many .obj files to be imported.  The upload procedure can take several minutes depending on the size and the number of files being imported.
<br>


## Instructions for Importing .obj Files

1. Select the **Use Remesh** box, and the **Smooth Shading** box, and set the **Remesh Resolution** setting to 7 (as shown in the image above); leave **Finalize Remesh** unchecked.

2. If the software you have used to make a model has saved its size (in microns) then leave the 'Scale (microns per pixel)' at 1.000. If the size of the models was not specified in the reconstruction software, give the pixel size here. For the sample .obj files provided, the models were made in ilastik from the images that had a pixel size of 0.01167 microns, so enter this value as the scale.

4. Click on **Import Object(s)**, navigate to the desired .obj file, and then click "Import" in this window.

5. After a few seconds the mesh (which is a dendrite in the provided examples) will appear in the 3D window.

6. Click on the "Modifiers" context tab (with the wrench icon) to finalize the Remesh (if **Finalize Remesh** was left unchecked on import).  From here the "Octree Depth" can be adjusted to suit the specific application and objects being imported.  When the parameters look acceptable, click "Apply" finalize the Remesh.
<br>


# Presetting Measurement Units from TrakEM2 and ilastik

To obtain meaningful measurements from NeuroMorph, lengths must correspond to known units.  Below we explain how to obtain the correct rescaling of imported meshes within Blender, by presetting measurement units in the segmentation-reconstruction software used to obtain the original meshes.

## Importing meshes from TrakEM2 (Fiji)

[TrakEM2](www.ini.uzh.ch/~acardona/trakem2.html) is an analysis tool in Fiji, specifically designed for the manual reconstruction and measurement of features in serial microscopy images. The reconstructions can be exported as .obj files.

TrakEM2 displays the serial images, and it is important to provide the image dimensions in the *Image- Properties* panel. These measurements must to be given in microns as these numbers are used by Blender. Therefore, if the voxel size is 5x5x16.5 nm (x,y,z), the parameters are loaded as 0.005x0.005x0165 microns.

<p align="center">
<img align="top" src="https://github.com/NeuroMorph-EPFL/NeuroMorph/blob/master/Images/Fiji1.png" />  
<img align="top" src="https://github.com/NeuroMorph-EPFL/NeuroMorph/blob/master/Images/Fiji2.png" /> 
</p>

TrakEM2 will retain this information, and is assigned to the reconstructed meshes, even when they are exported. Therefore, when importing the mesh to Blender there is no need to rescale the .obj files so a scale factor of 1:1 is given, ie 1 micron corresponding to 1 blender unit.

The setting for the import, therefore, should be to check the box marked 'Use scaling factor', and make sure the scale is 1.00.
<br>


## Importing meshes from ilastik

The [ilastik](www.ilastik.org) open source software allows semi-automated segmentation and 3D reconstruction of objects from EM stacks. ilastik does not allow the user to introduce a scale factor to the input stacks. Meshes exported from this software need to be rescaled according to their size directly in Blender.

Consider as an example a cube of serial images representing 5x5x5 microns, corresponding to 1001x1001x304 pixels (x,y,z).

When the .obj files are exported from Ilastik they need to be rescaled upon import to blender. In the case here, the meshes come from a stack whose side length is 5 microns, that comprises 304 pixels. Therefore, in this case the user must check the box labelled 'Rescale by pixel size' and 304 is given as 'Pixel number', and 5 as 'Image side length'. The meshes will then be rescaled correctly once imported.

**Important information about using Ilastik on EM image stacks**

When the stack is loaded into iLastik, if the voxels are not isotropic (such as in this case), images will need to be resampled to be able to export meshes with the correct x-y-z ratio. Three options are possible:  
* oversampling z to the x-y value
* downsampling x-y to the z value
* oversampling z and downsampling x-y to achieve a reasonable compromise

Oversampling z is not recommended as the smallest misalignment will result in resampled stacks showing artefacts severely affecting the segmentation. The software is high memory demanding. For a MacPro, 8 cores, 16GB RAM, sampling until 450x450x450 pixels represented a reasonable compromise between segmentation accuracy and time consumption to evaluate the segmentation.

<p align="center">
<img align="top" src="https://github.com/NeuroMorph-EPFL/NeuroMorph/blob/master/Images/Ilastik1.png" />  
</p>