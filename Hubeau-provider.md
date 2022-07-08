Since version 2.2, Lekan allows the user to load data from the remote server Hubeau thats provide real time flow data of French river (https://hubeau.eaufrance.fr).

As this data provider is only related to French data, the access to this provider is not in the default version of Lekan but is provided by a plugin. If you are interested to have access to the Hubeau server from Lekan, you can visit www.reos.site and leave a message.

## Open the server window

Access to the Hubeau server from Lekan is done from the "Gauged hydrograph" window associated with a watershed. After a click on Hubeau button ([[https://github.com/vcloarec/ReosProject/blob/master/images/providers/hub-eau/icon-hubeau-blue.svg|width=24px]]) on the top-left of his windows, all stations available in the server and in the extent of the map canvas will be displayed with marker on the position of each station. User can select a station by clicking on a map marker.

Once selected, the plot displays the selected data.

[[/images/hubeau.gif]]

Then to import the data, the user can choose to:

- Add simply the data: an internal link to the file will be created, and data will be loaded when the user opens Lekan or the project. The data can't be modified in Lekan. As hubeau provide real time data with a limited history, the data will change with time.
- Add a copy of the data:  the time series will be copied as a new time series in Lekan. The data can be modified, but there is no link anymore with the origin file.

