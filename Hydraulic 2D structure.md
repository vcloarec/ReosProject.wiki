Available since experimental [[version 2.2.90|https://github.com/vcloarec/ReosProject/releases/download/2.2.90/Lekan-2.2.90-install-win64.exe ]]

Hydraulic 2D structure are a hydraulic network element that represent a complete flow 2D model. As a part of a hydaulic network, its boundary conditions can be connected to other part of the network by hydraulic network link.

## Create new Hydraulic 2D Structure

To create a new Hydraulic 2D Structure, the user has to select the map tool "Structure 2D":

[[/images/hydraulic2DStructureMapTool.png|width=2=300px]]

With this tool, the user has to delineate the domain of the model by digitizing on the map. Note that a right click on an existing vector layer polygon feature allow the user to defined the domain by this polygon.

## Hydraulic 2D Structure properties

The entry to Hydraulic 2D Structure is through the properties window of this element (see [[Hydraulic network|Hydraulic Network#build-network-and-select elements]]).

[[/images/hydraulicStructureProperties.png|width=650px]]

The tool buttons on top right of the window under the name parameter allow the user to (from left to right):

- Enter in the window to edit the flow model, see [[Editing 2D flow model|Hydraulic-2D-Editing-flow-model]]
- Launch simulation, export simulation, or change settings of the simulation engine
- Change settings of scalar rendering on the map: selection of the variable, color ramp settings and mesh frame settings
- Change settings of vector field rendering: selection of the variable and vector displaying settings
- Open the 3D view.

Note that, if boundary conditions of the flow model are added / removed from the window to edit model (in "Structure page"), boundary conditions are edited from independent element properties windows. Indeed, in Lekan,  boundary conditions are considered as nodes part of the hydraulic network. See [[Hydraulic network|Hydraulic Network]] for more details about hydraulic network and [[Boundary conditions|Hydraulic-2D-Boundary-Conditions]].

**Properties depending on hydraulic scheme**

- Simulation configuration and associated parameters

## Supported flow 2D model engines

| Engine |   Creation | Import| Mesh frame editing|Boundary condition editing|Model export|
|--------|------------|-------|-------------------|--------------------------|------------|
| TELEMAC|     Yes    | No    | Yes               |Yes                       | Yes        |
| HEC-RAS|     No     | Yes   | No                |Yes                       | No         |



## General settings for TELEMAC solver

[[/images/engineToolButton.gif|width=290px]]

To run TELEMAC simulation from Lekan, it is necessary to setup information in the following window:

If the TELEMAC configuration does not support parallelization, the CPU Usage count has to be set to 1.

[[/images/telemacEngineSettings.png|width=500px]]



