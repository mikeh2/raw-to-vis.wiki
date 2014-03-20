##Parsing data

RAW provides s

raw.**parser**([*delimiter*])

Constructs a new parser for delimiter-separated values. If no delimiter is specified, the parser will automatically detect the delimiter, by looking from a list of commonly used delimiters. Currently the available delimiters are: commas `,`, semicolons `;`, tabs `\t`, colons `:` and vertical bars `|`.


**parser**(*string*)

Parse the *string*, returning an array of objects representing the parsed rows.



	[
		{ title : "Avatar", genre : "Action", budget : 425000000 },
		{ title : "The Blind Side", genre : "Drama", budget : 35000000 },
		...
	]

parser.**metadata**(*string*)

Returns an array of the dimensions in the data. For each dimension, a guessed type

	
	[
		{ key : "title", type : String },
		{ key : "genre", type : String },
		{ key : "budget", type : Number },
		...
	]


##Models



raw.**model**()

Constructs a new model. Since most (d3) charts require input data to be structured according to specific data models (e.g. [tree for a bubble chart](http://bl.ocks.org/mbostock/4063269#flare.json)), RAW provides an interface (both logical and graphical) to dynamically construct the model using the dimensions in the data.

A **model** works through a **map function** and one or more **map dimensions.** The map function takes the original data (as records) in input and transform them according to the desired model. Map dimensions allow to use 

Models can represent [one-to-one](http://en.wikipedia.org/wiki/Cardinality_(data_modeling\)), one-to-many or many-to-many transformations.

	var points = raw.model();

	
**model**(*records*)

Runs the mode.

model.**map**([*value*])

	points.map(function(data){
		// do stuff here with data...
	})

The default function is the identity function and it returns the original data.

	function value(data){
		return data;
	}
	
model.**dimension**()

Creates a new attribute. Attributes can be used in the map function to 


Raw will construct an interface module for each property.

	var size = point.key();	

**dimension**(*object*)

Given an object, returns the value(s) for the corresponding dimension(s). In case of multiple-keys attributes the returned value will be an array of the single values, for each key.

dimension.**types**(*types...*)

If *array* is specified, forces the attribute to accept only keys with those [data types](DataTypes). Currently, the following data types are available: Number, String, Date and Boolean. The types can be listed both as built-in Javascript classes (e.g. `Number`) or their names (e.g. `"number"`). By default all the previous data types are accepted.

dimension.**multiple**([*boolean*])

If *boolean* is specified, enables or disables multiple keys accordingly. By default, this option is disabled and each attribute accepts only one key.

dimension.**optional**([*boolean*])

If *boolean* is specified, makes the attribute optional or not accordingly. Currently, making an attribute optional means only that it will appear after all the others (non optional) attributes in the user interface. The default value is false.

dimension.**value**([*value*])

If *keys* is specified, sets the current list of keys of the attribute using the specified *keys*. If *keys* is not specified, returns the current list of keys associated to the attribute.

	function(d){
		return d.genre;
	}


dimension.**title**([*text*])

If *text* is specified, sets the title to be displayed to the specified text. If *text* is not specified, returns the current title. The default value is "Untitled".

dimension.**description**([*text*])

If *text* is specified, sets the description to be displayed to the specified text. If *text* is not specified, returns the current description. The default value is *null*.

Example:


	var points = raw.model();
	
	var x = points.dimension()
		.title('X axis')
		.types(Number, Date)
	
	var y = points.dimension()
		.title('Y axis')
		.types(Number, Date)
	
	points.map(function(data){
		return data.map(function(d){
        	return {
        		x : +x(d),
        		y : +y(d)
        	};
    	})
	})


###Built-in models

raw.models.**points**(*records*)

raw.models.**tree**(*records*)

raw.models.**graph**(*records*)

raw.models.**identity**(*records*)

	
##Charts

raw.**chart**

	var treemap = raw.chart();

chart.**title**([*value*])

	treemap.title("Treemap")

chart.**description**([*value*])

	treemap.description("A treemap is a…")

chart.**model**([*model*])

Model has to be a raw.model instance.

	treemap.model(hierarchy)

chart.**draw**(*value*)

This function resembles the Reusable Chart, where selection, data and options are passed to the function.

*selection* represents the d3.selection where the chart will be placed, *data*
 are the data already transformed by the *model* function and *options* are the options the user defined.


	treemap.draw(function(selection, data){
		// draw here in the selection, using data
		// ...
	})

In this way, the **reusable chart syntax is preserved,** and the chart can be called as any other reusable.

	d3.select(element)
  	  .datum(data)
  	  .call(treemap)

chart.**option**(*name*)

option.**title**(*value*)

option.**description**(*value*)

option.**type**(*value*)

checkbox
number
text
select
color
