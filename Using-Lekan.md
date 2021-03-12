# Working with GIS data

Lekan is a stand-alone application that used QGIS as a map engine in the back-end. It allows the user to take advantage of QGIS's asset for displaying a map. The supported layers type are almost the type supported by QGIS. The main formats of vector layers, raster layers and mesh layers are supported for displaying.

To load GIS layers in Lekan, two possibilities :

- Load a QGIS project [[https://github.com/vcloarec/ReosProject/blob/master/images/openQGISProject.svg|width=24px]] : layers linked to the project will be displayed with the same styling as defined in QGIS
- Load layers one by one. Layers can be styling using the layer properties windows.

When saving the Lekan project, GIS layers loaded and styled will persist.

# Delineate watershed

## Delineate watershed automatically from a DEM

Lekan allows delineating automatically watershed from a raster DEM.

[[https://github.com/vcloarec/ReosProject/blob/master/delineate_r.gif]]

First, it is necessary to register the raster layer as a DEM: right-click on the layer and choose "Register as Digital Elevation Model". Severals raster layer can be registered as a DEM, and an indicator is present to inform the user the layer is registered as a DEM ([[https://github.com/vcloarec/ReosProject/blob/master/images/dem.svg|width=24px]]).

Then open the "Watershed Delineating Tool" [[https://github.com/vcloarec/ReosProject/blob/master/images/delineateWatershed.svg|width=24px]].

Be sure to be in the "Automatic from DEM" mode and choose the DEM you want.

Then click on the "Draw downstream line" button [[https://github.com/vcloarec/ReosProject/blob/master/images/downStreamSelection.png|width=24px]]. Here the aim is to draw the line that intersects the flow on the downstream extremity of the watershed. So, draw this line on the map. Right-click to finish the drawing.

If the first watershed delineated or the new delineating is outside any already delineated watershed, it is necessary to choose an estimated extent of the watershed. It is necessary to avoid the algorithm to consider all the raster DEM, which would take too much time.

If necessary, the map tool  [[https://github.com/vcloarec/ReosProject/blob/master/images/extentWatershedSelection.png]] is automatically selected, so draw the rectangle on the map (keep press the left button and release once the extent is defined).

Then press the "Delineate Watershed" button (if everything is OK, this button is now enabled), and the watershed will be delineated.

If the delineating intersect the estimated extent, it will be necessary to define this extent again.

If not, the "Validate Watershed" button will be enabled. Press it to validate the watershed. Then the watershed tree will be populated with the new one.

To delineate other watersheds, repeat the process.

Note that if the downstream line is drawn in an existing automatically delineated watershed with the **same** raster DEM, the algorithm will use the previous calculation to delineate the new one, that why it is faster to delineate a subwatershed. There is no need to draw an estimated extent.

There is also the possibility to use burning lines [[https://github.com/vcloarec/ReosProject/blob/master/images/burningLine.png]]. With these lines, the DEM level will be burnt on the line; that is to say, the level on each point will be interpolated between the level of the extremity of the burning line. This could be useful, for example, to go through road embankments, DEM imprecision or errors.

## Delineate watershed manually

It is also possible to delineate watershed manually, drawing a polygon with the mouse.

Choose the mode "Manual delineating", then use the map tool "Draw watershed manually" [[https://github.com/vcloarec/ReosProject/blob/master/images/delineateWatershed.svg|width=24px]] on the same windows.

Draw the polygon of the watershed delineating and right-click when finished. As Lekan needs to know the watershed's outlet point, click where this outlet is to terminate the digitizing. Then validation of the watershed is possible in the delineating windows. This validation will send this new watershed to the watershed tree.

It is also possible to edit an existing watershed with the map tool "Edit watershed manually" [[https://github.com/vcloarec/ReosProject/blob/master/images/editWatershed.svg|width=24px]]. This edition is also possible for automatically delineated watersheds.

# The watershed tree

# Longitudinal profile