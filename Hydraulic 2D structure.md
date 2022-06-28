Available since experimental [[version 2.2.90|https://github.com/vcloarec/ReosProject/releases/download/2.2.90/Lekan-2.2.90-install-win64.exe ]]

Hydraulic 2D structure are a hydraulic network type that represent a complete flow 2D model. As a part of a hydaulic network, its biundary conditions can be connected to other part of the network by hydraulic network link.

## Create new Hydraulic 2D Structure

To create a new Hydraulic 2D Structure, the user has to select the map tool "Structure 2D":

[[/images/hydraulic2DStructureMapTool.png|width=2=300px]]

With this tool, the user has to delineate the domain of the model by digitizing on the map. Note that a right click on an existing vector layer polygon feature allow the user to defined the domain by the polygon.

## Hydraulic 2D Structure properties

The entry to Hydraulic 2D Structure is through the properties window of this element (see [[Hydraulic network|Hydraulic Network#build-network-and-select elements]]).

[[/images/hydraulicStructureProperties.png|width=650px]]

The tool buttons on top right of the window under the name parameter allow the user to (from left to right):

- Enter in the window to edit the flow model
- Launch simulation, export simulation, or change settings of the simulation engine
- Change settings of scalar rendering on the map: selection of the variable, color ramp settings and mesh frame settings
- Change settings of vector field rendering: selection of the variable and vector displaying settings
- Open the 3D view.

## Editing the flow model

Once entered in editing, several pages allow the user to edit the flow model. The different pages can be chosen from the list on the left on the window. These pages are:

-  [[https://github.com/vcloarec/ReosProject/blob/master/images/menuStructure.svg|width=24px]] **Structure**: editing of the structure lines, holes, boundary conditions, and mesh generation algorithm choice.
-  [[https://github.com/vcloarec/ReosProject/blob/master/images/menuMeshReslution.svg|width=24px]] **Mesh Resolution**: drawing of polygon associated with mesh element sizes, allowing the user to vary the resolution of the mesh.
-  [[https://github.com/vcloarec/ReosProject/blob/master/images/dem.svg|width=24px]] **Topography**: handling Digital Elevation Models to drap topographies on the mesh.
-  [[https://github.com/vcloarec/ReosProject/blob/master/images/editMeshFrame.svg|width=24px]] **Edit elements / Mesh quality**: mesh elements editing and mesh quality checking.
-  [[https://github.com/vcloarec/ReosProject/blob/master/images/roughness.svg|width=24px]] **Roughness**: drawing of polygon associated with roughness value, allowing the user to vary the roughness of the flow model.
-  [[https://github.com/vcloarec/ReosProject/blob/master/images/settings.svg|width=24px]] **Simulation Configuration**: choosing the simulation engine and simulation settings.

## Settings for TELEMAC engine

[[/images/engineToolButton.gif|width=290px]]

To run TELEMAC simulation from Lekan, it is necessary to setup information in the following window:

If the TELEMAC configuration does not support parallelization, the CPU Usage count has to be set to 1.





