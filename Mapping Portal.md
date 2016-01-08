
#Mapping Portal

This section covers the features of the main Mapping Portal which the public can use. Features will be broken into two categories: Toolbox and Map. Below you can see each of these sections in the Mapping Portal.


![](imgs/main.png)



##Interface: “Layers” Toolbox

The Layers Toolbox is located on the left of the Mapping Portal page and provides the user with information on layers and control over what layers/filters are visible on the map. 

![](imgs/toolbox/toolbox_main.png)


|Feature 			|Description 	
|---				|---			
|Hide/Show Toolbox 	|To close or open the toolbox click the directional carat (“<” or “>”) in the top right corner of the Toolbox.
|Groups 			|Some layers may be grouped which allows them to be displayed at the same time. (See: Editor > Fields > Group for details on setting up groups)
|Zoom to Extent 	|Layers with an extent defined will have a “Zoom to Extent” button available below the layer name. This will button will adjust the map to the predefined extents.
|Description 		|The layer description contains details or general information about the layer. This may contain links, images or other basic HTML elements.
|More Info Link 	|The “More Info” link provides a link to a page where additional details about the layer can be found.
|Filters 			|Layer filters allow the user to select a subsection of the current layer. By default no filters are selected and all data for the layer is available.
|Fields 			|to be added





##Interface: Map

The Map displays geospatial data and contains a number of useful tools and features to assist users.





###Map Buttons

Map buttons are located in the top left corner of the map and provide several useful features.

![](imgs/map/map_buttons.png)


|Button |Description
|---	|---
Toggle Draw Tools 	 	|toggles the measurement & draw tools located along the left side of the map below the Map Buttons (more details below).
|Generate Link 			|The Generate Link button saves the current map state to a URL that you can bookmark and revisit later or share with others. After clicking on the Generate Link button the address bar will automatically be updated and is ready to be copied or bookmarked.
|Print Report 			|Use the Print Report button to generate a one page PDF report based on the current map state. The report will include the current map view, the current active legend, the names of all active layer, the coordinates of the map center, the date the report was generated and a link to map at the time the report was generated.
|Search 				|search for coordinates or place name



## Share Map

Generate link or print out report to pdf

![](imgs/map/share.png)


## Search

The search tool opens up a small window just below the Map Buttons which will allow you to search for a location by coordinates or using a place name or address. When the search finds a location, it places a marker on the map for you to identify the location. To remove the marker just click the “Clear” button in the search window. <br> You can open and close the search window by clicking on the Search button at any time.
![](imgs/map/search.png)


###Measurement Tool

The measure tool is activated by clicking on the button just below the zoom buttons. Clicking anywhere on the map places the start location and clicking again creates a line with a measurement between the two points. Additional clicks will create polygons and update the measurements with path distance as well as area. When you have completed your shape, click "finish measurement" in the tooltip. 
Once you have closed a measurement you can create additional measurements or click on existing measurements for the option to center on them or delete them.

![](imgs/map/measure.jpg)




###Draw Tools

The Draw Tools allow you to make custom annotations directly on the map - below the measurement tool are 5 buttons to create a line, polygon, square, circle or place a marker. Each of these can then be edited or deleted by using the two buttons at the bottom of the  Draw Tools bar.

To edit: Click on the “edit” button and move drawing vertices (or markers) as desired. Click “Save”.

To delete: Click on the “delete” button. Next, click on the drawing or marker that you want to delete. Click “Save”.

![](imgs/map/draw.jpg)






###Base Layers

Base layers, or the background of the map, are tile layers developed and provided by various external sources. These allow you to view the data available through the CCB Mapping Portal in various contexts such as a street map, aerial imagery and a gray scale map. 

![](imgs/map/basemaps.jpg)
![](imgs/map/basemaps_toogle.jpg)


The base layers menu can be opened by clicking on the icon in the top right corner of the map.



###Legend

The Legend is located in the bottom right corner of the map and contains layer information and legend display controls.

|						|			
|---					 |---
|Legend 				|This shows details for the selected legend tab.
|Legend Tabs 			|These tabs are located directly below the actual legend and allow you to switch between legends when multiple layers are active. To switch legends, click on the tab for the layer you wish to view the legend. You can hide the legend by clicking on the active legend tab.

![](imgs/map/legends.png)



###Feature Information

Feature information is display when you hover or click on a point, line, or polygon of a layer. Information displayed when hovering usually only contains a few fields, while information displayed after a click usually contains more detailed information.

![](imgs/map/popup.png)







