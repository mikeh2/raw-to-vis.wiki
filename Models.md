##Models

Since most (D3) layouts operates on specific data structures (e.g. [hierarchies for Bubble Charts](http://bl.ocks.org/mbostock/4063269#flare.json) or [nodes-links for Force-directed Graphs](http://bl.ocks.org/mbostock/4062045#miserables.json)), RAW provides an interface (both logical and graphical) to let users transforming the data into the appropriate structure required by the chart. This can be done through **models.** In short, a model transforms data records into the 'something else' charts need to work with. Differently from the native JavaScript `map` function (which always creates a one-to-one map), models can return any sort of object (i.e. arrays, objects, numbers, strings...). RAW will create the necessary GUI elements to let the users decide which dimensions using within the transformation process.


raw.**model**()

Constructs a new model. A model works through a [map function](http://) and one or more [map dimensions.](http://) The map function takes the original data (records) in input and transform them into the structure required by the chart. Model dimensions define those transformation variables needed to be exposed to - and controlled by - the user.
	
**model**(*records*)

Applies the model on the data, by running the map function to the *records*. **Within the RAW application there is no need to directly call the model**, since it will be automatically called before the chart, passing it the structured data.

model.**map**([*function*])

If *function* is specified, sets the map function to the specified function. If *function* is not specified, returns the current map function. The map function is invoked for the (whole) input data and can return any value needed by the chart (usually arrays or objects).

The default map function is the identity function and thus returns the input data.

```javascript
function map(data) {
	return data;
}
```

model.**dimensions**()

Returns the dimensions associated to the model. Dimensions are stored as a [d3.map](http://) object.

model.**clear**()

Reset all the dimensions in the model by calling the [clear](http://) method of each dimension.

model.**dimension**([*name*])

Constructs a new dimension. Dimensions are used to expose map variables to the users, allowing them to choose the appropriate column(s) to build the structure. For each dimension in the model, RAW  creates a GUI element which allows the user to associate the dimension with one or more columns in the data.

If *name* is specified, it will be used to identify and retrieve the dimension. Otherwise, a default unique identifier will be created.

**dimension**(*object*)

If *object* is specified, returns the value(s) for the column(s) associated to the dimension. In case of multiple columns, an array containing the corresponding value for each column will be returned.

If *object* is not specified, returns the column or the columns addociated with the dimensions.

Dimensions are meant to be called within the map function to access the columns chosen by the user and use them within the transformation process.

dimension.**multiple**([*boolean*])

If *boolean* is specified, enables or disables multiple columns accordingly. If boolean is not specified, returns the current multiple value. By default, this option is disabled and each dimension can be associated only to one column. When *boolean* is `true` users could associate any number of columns to the dimension.

dimension.**types**(*types...*)

If *types* is specified, forces the dimensions to accept only columns with those [data types](DataTypes). Currently, the following data types are available: `Number`, `String`, `Date`. The types need to be listed as built-in Javascript classes (e.g. `Number`). 
If *types* is not specified, returns the currently accepted types. By default all the previous data types are accepted.

dimension.**title**([*text*])

If *text* is specified, sets the title of the dimension to the specified text. If *text* is not specified, returns the current title. The default value is "Untitled". The title will be displayed in the GUI.

dimension.**description**([*text*])

If *text* is specified, sets the description to be displayed to the specified text. If *text* is not specified, returns the current description. The default value is *null*.

dimension.**clear**()

Reset the value of the dimension, by clearing its value.

##Built-in Models

Since most of the layouts share the same structures, RAW comes with some built-in models, ready to be used in new charts. While it is possible to modify these models (like any other model), by changing both their dimensions and their map function, they are meant to be used as they are.

```javascript
var points = raw.models.points();  
var chart = raw.chart()
	.model(points)
```

However, since often not all the dimensions in the model are needed by our charts, it is possible to remove them:

```javascript
var points = raw.models.points();

// removing the color dimension
points.dimensions().remove('color');

var chart = raw.chart()
	.model(points)
```

**Important!** Be aware that removing the dimensions will not change their behavior within the map function but it will simply set their value to *null* and remove them from the GUI.
		
###Points

This model creates an array of points. Each point is an object with two coordinates (`x` and `y`) and three basic properties (`size`, `label` and `color`). This model is useful when the chart needs to work with points within a Carthesian coordinate system (e.g. Scatter Plots or Voronoi Tessellations).


raw.models.**points**(*records*)

Creates a new model to transform data records into an array of points. 

**x**

Controls the X coordinate of the points. It can be associated only to a single *Number* columns.  

**y**

Controls the Y coordinate of the points. It can be associated only to a single *Number* columns.  

**size**

Controls the size of the points. It can be associated only to a single *Number* columns.  

**color**

Controls the color of the points. It can be associated to a single column, of any type.

**label**

Controls the label of the points. It can be associated to one or more columns, of any type.

####Example

######Input

	Movie,Genre,Production Budget,Total Domestic Box Office,Rating IMDB
	Avatar,Action,425000000,760507625,"8,0"
	Finding Nemo,Adventure,94000000,380529370,"8,1"
	Ghostbusters,Comedy,30000000,238632124,"7,8"
	Iron Man 3,Action,200000000,396702239,"7,6"
	...

######Dimensions

"Production Budget" as *x*  
"Total Domestic Box Office" as *y*  
"Genre" as *color*  
"Movie" as *label*


######Output

	[
		{"x":425000000,"y":760507625,"size":1,"color":"Action","label":["Avatar"]},
		{"x":94000000,"y":380529370,"size":1,"color":"Adventure","label":["Finding Nemo"]},
		{"x":30000000,"y":238632124,"size":1,"color":"Comedy","label":["Ghostbusters"]},
		{"x":200000000,"y":396702239,"size":1,"color":"Action","label":["Iron Man 3"]},
		...
	]

###Tree

The tree model allows the construction of trees (or hierarchies) data structures. This model can be used for those charts that operates with nested structures (e.g. Treemaps, Circle Packings, Dendrograms). The structure is constructed by defining the sequence of properties to be nested through the `hierarchy` dimension. Each leaf of the tree can than have a `size` a `color` and a `label` property. Moreover, for each branch and leaf of the tree it is possible to retrieve the corresponding level of nesting, through the `class` property.


raw.models.**tree**(*records*)

Creates a new model to transform data records into a hierarchical structure. 

**hierarchy**

This dimension controls the hierarchy of properties the tree will be constructed through. The order of the columns matters since it defines whether a property is parent or child of the other. This dimension can be associated to one or more columns, of any type.

**size**

Controls the size of the leaves. Since the nested structure of the tree, this dimension can be used also to get the size of the branches too.
It can be associated only to a single *Number* columns.

**color**

Controls the color of the leaves. It can be associated to a single column, of any type.

**label**

Controls the label of the leaves. It can be associated to one or more columns, of any type.

####Example

######Input

	Movie,Genre,Production Budget,Total Domestic Box Office,Rating IMDB
	Avatar,Action,425000000,760507625,"8,0"
	Iron Man 3,Action,200000000,396702239,"7,6"
	Finding Nemo,Adventure,94000000,380529370,"8,1"
	Ghostbusters,Comedy,30000000,238632124,"7,8"
	...

######Dimensions

"Genre", "Movie" as *steps*  
"Production Budget" as *size*  
"Genre" as *color*
"Movie" as *label*

######Output

	{
		"children":
		[
			{
				"name":"Action",
				"class":"Genre",
				"children":
				[
					{
						"name":"Avatar",
						"class":"Movie",
						"size":425000000,
						"color":"Action",
						"label":
						[
							"Avatar"
						]
					},
					{
						"name":"Iron Man 3",
						"class":"Movie",
						"size":200000000,
						"color":"Action",
						"label":
						[
							"Iron Man 3"
						]
					},
					...
				]
			}
			...
		]
	}



###Graph

This model constructs a graph structure. It can be used for charts that works with node-link inputs (e.g. Sankey/Alluvial Diagrams, Force Directed Graphs). The nodes and the links are defined through the *steps*  dimension: nodes are created for each single value in the columns, while links are constructed through the [Carthesian product](http://en.wikipedia.org/wiki/Cartesian_product) between each dimension and the next one.

The output structure is an object containing two arrays: `nodes` and `links`. Each *node* has a `name` property corresponding to the single value of the column and a `group` property which indicates the column it belongs to. Each link has a `source` property containing the index (position) of the source node in the *nodes* array and a `target` property for the target node. Moreover, each link has a `value` property defining the weight of the link. Such a `value` can be controlled through the *size* dimension. By default, the value corresponds to the occurrencies of the source-target pair (i.e. how many times in the data the source and target values appear on the same row).


raw.models.**graph**(*records*)

**steps**

Controls the size of the links. It can be associated to two or more columns, of any type.  


**size**

Controls the size of the links. It can be associated only to a single *Number* columns.  


####Example

######Input

	Movie,Genre,Production Budget,Total Domestic Box Office,Rating IMDB
	Avatar,Action,425000000,760507625,"8,0"
	Finding Nemo,Adventure,94000000,380529370,"8,1"
	Ghostbusters,Comedy,30000000,238632124,"7,8"
	Iron Man 3,Action,200000000,396702239,"7,6"
	...

######Dimensions

"Genre", "Movie" as *steps*  

######Output Example

	{
		"nodes":
		[
			{"name":"Action","group":"Genre"},
			{"name":"Adventure","group":"Genre"},
			{"name":"Comedy","group":"Genre"},
			...
		],
		
		"links":
		[
			{"source":0,"target":6,"value":1},
			{"source":0,"target":10,"value":1},
			{"source":0,"target":11,"value":1},
			{"source":0,"target":16,"value":1},
			...
		]
	}
	
##Charts

raw.**chart**()

Constructs a new chart. 


chart.**model**([*model*])

If *model* is specified, sets the model used by the chart to the specified model. The model will be applied on the user dataset to obtain the data structure expected by the chart, according to the dimensions chosen by the user (see [Model](http://) for more information). If *model* is not specified, returns the current model. The default value is the identity model.

chart.**title**([*text*])

If *text* is specified, sets the title of the chart to the specified text. If *text* is not specified, returns the current title. The default value is "Untitled". The title will be displayed in the GUI.


chart.**description**([*text*])

If *text* is specified, sets the description to be displayed to the specified text. If *text* is not specified, returns the current description. The default value is *null*.


chart.**draw**([*function*])

If *function* is specified, sets the drawing function to the specified function. If *function* is not specified, returns the current drawing function. The drawing function is passed two arguments: the *selection* and the *data*. The *selection* represents the SVG element where drawing the visualization, while *data* is the data structure resulting from running the model on the original records:


	function(selection,data) {
		// generate chart here...
	}

This function must contain the code necessary to generate the chart on the *selection* and using the *data*. Chart options (see below) must be used in this function to access the current values users selected for the corresponding values.

The draw function will be called any time the users change an option value. **The svg will be cleared everytime before calling this function.** In this way, D3's [enter-update-exit pattern](http://) does not make much sense within RAW's charts, since the *selection* is always empty when passed to the draw function. Since RAW is meant to be a tool for the production of non-interactive visualizations, to be furtherly elaborated using vector-graphics tools, this should not be perceived as a limitation, but, at the contrary, as a way to simplify charts' drawing code.

In order to include all the styles within the SVG code and allow the users to export exactly what they are looking at in RAW, **CSS styles cannot be used.** Every style or attribute declaration has to be explicitly defined in the draw function (i.e. through [.style](https://github.com/mbostock/d3/wiki/Selections#style) or [.attr](https://github.com/mbostock/d3/wiki/Selections#attr) D3's operators).

  	  
##Chart Options

Chart options allow to bind chart variables to interface elements, allowing the user to control them. For each option, RAW constructs an adeguate interface element. RAW allows to create only certain types of option. Currently, the following types are available: number, checkbox, list and color. Each of this type of option provides specific methods (see below), however a set of methods are available to all the types.

###General methods (available to all the types of Options)


option.**title**([*text*])

If *text* is specified, sets the title of the option to the specified text. If *text* is not specified, returns the current title. The default value is "Untitled". The title will be displayed in the GUI to indicate the user what the option is about.

option.**description**([*text*])

If *text* is specified, sets the description to be displayed to the specified text. If *text* is not specified, returns the current description. The default value is *null*.

option.**type**()

Returns the option type as a string (i.e. `'number'` for number options).

option.**defaultValue**([*value*])

If *value* is specified, sets the initial value to the specified value. If *value* is not specified, returns the current defualt value. By default *deafultValue* is *null*.

option.**reset**()

Resets the option to its *defaultValue*.

###Number

Numbers bind numeric values to numeric INPUT elements.  

chart.**number**()

Constructs a numeric option. 

**number**()

Returns the numeric value bound to this option.

number.**fitToWidth**([*boolean*])

If *boolean* is specified, enables or disables the possibility to set the value of this option equal to the width of the avialble space in the browser. This can be useful to provide the user the possibility to set the width of the visualization to occupy all the available horizontal space. If *boolean* is not specified, returns the current value. By default this feature is disabled.

###Checkbox

Checkboxes bind boolean values to CHECKBOX elements.

chart.**checkbox**()

Constructs a checkbox option.

**checkbox**()

Returns the boolean value bound to this option.

###List

Lists bind values to SELECT elements. The user could choose one of the values through a dropdown menu.

chart.**list**()

Constructs a list option.

**list**()

Returns the value currently selected.

list.**values**([*array*])

If *array* is specified, sets the array of possible values to the specified array. If *array* is not specified, returns the list of possible values.


###Color

Colors bind color scales to color picker elements. Users can choose both the type of scale they want to use (e.g. ordinal, linear, ...) and the colors for the single values of the scale.

chart.**color**()

Constructs a new color option.

color.**domain**([*colors*[, *accessor*]])

If *colors* is specified, sets the domain of the color scale to *colors*. If colors is not specified, returns the current domain of the color scale. An optional *accessor* function may be specified, which is equivalent to calling *colors.map(accessor)* before setting the color domain. 

**This method must be called before using the color scale in the draw function.
**


##Parsing data


raw.**parser**([*delimiter*])

Constructs a new parser for delimiter-separated values. If *delimiter* is specified, it will be used to parse the data. If *delimiter* is not specified, the parser will automatically detect the delimiter by choosing it from a list of commonly used delimiters. Currently the available delimiters are: commas `,`, semicolons `;`, tabs `\t`, colons `:` and vertical bars `|`.


**parser**(*string*)

Parse the *string*, returning an array of objects representing the parsed rows.


```javascript
[
	{ title : "Avatar", genre : "Action", budget : 425000000 },
	{ title : "The Blind Side", genre : "Drama", budget : 35000000 },
	... 
]
```

parser.**metadata**(*string*)

Returns an array of the dimensions in the data. Each dimension is an object with: a *key* property with the actual name of the dimension; a *type* property indicating a guessed data type for that dimension. The data type is based on the mode of all the types for all the values in that dimension. Currently three types are available: *numbers*, *strings* and *dates*. The types are used within RAW to help the users better understanding what they can - or can not - do with their data dimensions (see Models for more information).

	
```javascript
[
	{ key : "title", type : 'string' },
	{ key : "genre", type : 'string' },
	{ key : "budget", type : 'number' },
	...
]
```

