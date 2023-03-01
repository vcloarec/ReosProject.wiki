Available for version 2.2.9X or later.

Hydraulic 2D structure are a hydraulic network element that represent a complete flow 2D model. As a part of a hydaulic network, its boundary conditions can be connected to other part of the network by hydraulic network link. 2D models of different type can be connected, one sending output hydrograph to other one as input.

## Add a new Hydraulic 2D Structure

There are two ways to add a new hydraulic 2D structure to the Lekan project:

- Create a new hydraulic structure from scratch
- Import a existing 2D flow model defined externally

### Create a new hydraulic structure from scratch

To create a new Hydraulic 2D Structure, the user has to select the map tool "Structure 2D":

[[/images/hydraulic2DStructureMapTool.png|width=2=300px]]

With this tool, the user has to delineate the domain of the model by digitizing on the map. Note that a right click on an existing vector layer polygon feature allow the user to defined the domain with this polygon.

### Import a existing 2D flow model

If importing a 2D structure is possible (if at least one available simulation engine supports import), an arrow is displayed on the right of the button [[https://github.com/vcloarec/ReosProject/blob/master/images/addHydraulicStructure2D.svg|width=24px]].

Clicking on this arrow bring up a menu with a line "Import Structure 2D". If the user choose this line, the following window appears (here for HEC-RAS):

[[/images/importStructure2dWidget.png|width=350px]]

The user can choose which simulation engine to import and simulation engine specific settings will be available.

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

| Engine |   Creation | Import  | Mesh frame editing|Add/remove boundary conditions|Boundary conditions editing|Model export| Run simulation|
|--------|------------|---------|-------------------|------------------------------|---------------------------|------------|---------------|
| TELEMAC| **Yes**    | No      | **Yes**           |**Yes**                       |**Yes**                    | **Yes**    | **Yes**       |
| HEC-RAS| No         | **Yes** | No                |No                            |**Yes**                    | No         | **Yes**       |

- _Creation_: User can create a new 2D flow model from scratch.

- _Import_: An existing model can be imported.

- _Mesh frame editing_: The mesh frame of the structure can be edited.

- _Add/remove boundary conditions_: Boundary conditions can be added to the model and removed.

- _Boundary condition editing_: Boundary conditions type can be changed and the condition fonfiguration can be changed.

- _Model export_: The structure 2D can be exported to be run externally.

- _Run simulation_: The model of the structure can be run from Lekan. 


Specific documentation on the use of these engines in Lekan is provided in dedicated pages:

- [[TELEMAC|Hydraulic 2D TELEMAC]]
- [[HEC-RAS|Hydraulic 2D HEC-RAS]]

## General settings

Depending of simulation engines, some general settings can be necessary to run simulation.

[[/images/engineToolButton.gif|width=290px]]

Choosing "Engine Settings" in the menu above leads to open a windows with general settings specific to the current simulation of 2D structure.



