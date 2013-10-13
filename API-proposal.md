#APIs proposal (aka Reusable Charts)

The idea is to use APIs instead of objects. In this way a chart and a model can be defined using the APIs.

##Models


raw.**model**

	var hierarchy = raw.model();

model.**option**(*name*)

option.**title**(*value*)

option.**accept**(*value*)

option.**multiple**(*value*)

	hierarchy.option("dimensions")
			 .title("Dimensions")
			 .accept(String)
			 .accept(Number)
			 .multiple(true)

model.**transform**(*value*)

	hierarchy.transform(function(data, options){
		// do stuff here with data and options
		// you can access options by calling them:
		// e.g. options.dimensions()
	})

model.**save(***[name]*)

Make the model available globally (for other charts)

	hierarchy.save("hierarchy")

Now the model can be accessed in this way:

	raw.models.hierarchy

Example (points model for scatterplot):

	points.option("x")
		   .title("X Axis")
		   .accept(Number)
		   .multiple(false)
	
	points.option("y")
		   .title("Y Axis")
		   .accept(Number)
		   .multiple(false)

	points.transform(function (data, options){
		var points = [];
	    data.forEach(function(d){
	  		var point = {};
	  		point.x = options.x().length ? parseFloat(d[options.x()[0]]) : 0;
	  		point.y = options.y().length ? parseFloat(d[options.y()[0]]) : 0;  
	    	points.push(point);
	  	})
	 	return points;
	})
	
That's it!

##Charts

raw.**chart**

	var treemap = raw.chart();

chart.**title**(*value*)

	treemap.title("Treemap")

chart.**description**(*value*)

	treemap.description("A treemap is a…")

chart.**model**(*model*)

Model has to be a raw.model instance.

	treemap.model(hierarchy)

chart.**option**(*name*)

option.**title**(*value*)

option.**description**(*value*)

option.**type**(*value*)

chart.**draw**(*value*)

This function resembles the Reusable Chart, where selection, data and options are passed to the function.

*selection* represents the d3.selection where the chart will be placed, *data*
 are the data already transformed by the *model* function and *options* are the options the user defined.


	treemap.draw(function(selection, data, options){
		// draw here with selction, data and options
		// ...
	})

In this way, the **reusable chart syntax is preserved,** and the chart can be called as any other reusable.

	d3.select(element)
  	  .datum(data)
  	  .call(treemap)
