The **Proximity Analysis** module calculates the regions of two surfaces that are within a given distance of each other. Provides meshes and outputs surface area data for analysis.

The **Sphere to Surface Distances** tool computes the closest distance from each vesicle sphere to a synapse mesh. Outputs list of distances from each vesicle.

<p align="center">
<img height="175px" src="https://github.com/NeuroMorph-EPFL/NeuroMorph/blob/master/Images/proximity_before.png" /> <img height="175px" src="https://github.com/NeuroMorph-EPFL/NeuroMorph/blob/master/Images/proximity_after.png" /></p>

# Proximity Analysis

<img src="https://github.com/NeuroMorph-EPFL/NeuroMorph/blob/master/Images/prox_panel.png‎" />

### Selecting Objects for Analysis
* Select first object, then click {{Button|Set Object 1}}.
* Select second object, then click {{Button|Set Object 2}}.
* Object order does not matter.


### Define Search Distance
* Enter the desired search distance as the "Max Distance".  The computation will search for all distinct regions of the two object surfaces that are within this distance of each other.  See "d" in the image below.

<img height="200px" src="https://github.com/NeuroMorph-EPFL/NeuroMorph/blob/master/Images/proximity_close_d.png‎" />

### Perform Calculation

* Define the output file name and location where the interacting region surface areas will be exported.
* Click {{Button|Compute Interactions}}.  Computation time grows exponentially with the number of vertices, so can take minutes (or even hours) for large objects.


### Output

* All interacting sub-regions of the two input objects will be created as children of the original objects.  The objects are initially not visible, but can be viewed individually, or all made visible using the [https://wiki.blender.org/index.php/Extensions:2.6/Py/Scripts/NeuroMorph/Other_Tools NeuroMorph Parent-Child Tools].  For example, see image of two interacting regions below.

<p align="center">
<img src="https://github.com/NeuroMorph-EPFL/NeuroMorph/blob/master/Images/proximity_before_real.png‎" /> 
<img src="https://github.com/NeuroMorph-EPFL/NeuroMorph/blob/master/Images/proximity_after_real.png‎" />
</p>