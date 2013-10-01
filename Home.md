**Raw** is an open web tool developed at the [DensityDesign Research Lab](http://www.densitydesign.org) (Politecnico di Milano) to create custom vector-based visualizations on top of the amazing [d3.js](https://github.com/mbostock/d3) library by [Mike Bostock](http://bost.ocks.org/mike/).
Primarily conceived as a tool for designers and vis geeks, **Raw** aims at providing a missing link  between spreadsheet applications (e.g. Microsoft Excel, Apple Numbers, OpenRefine) and vector graphics editors (e.g. Adobe Illustrator, Inkscape, ...).

**Raw** works with delimiter-separated values (i.e. csv and tsv files) as well as with copied-and-pasted texts from other applications (e.g. Microsoft Excel, TextWrangler, TextEdit). Based on the [svg](http://en.wikipedia.org/wiki/Svg) format, visualizations can be easily imported in and edited with vector graphics applications for further refinements, or directly embedded into web pages.

Knowing the need of working with sensitive information, the data uploaded to **Raw** is processed only by the web browser: no server-side operation or storage are performed - no one will see, touch or copy your data!

**Raw** is also highly customizable and extensible, accepting new custom layouts defined by users. For more information about how to add or edit layouts, see the Documentation section.

##Resources

* [[FAQs]]
* [[Developer Guide]]


##Installing

###Requirements

- [git](http://git-scm.com/book/en/Getting-Started-Installing-Git)
- [Node.js](http://nodejs.org/download/) 
- [Bower](http://bower.io/#installing-bower)

You can download the full repository here:

- [https://github.com/densitydesign/raw/archive/master.zip](https://github.com/densitydesign/raw/archive/master.zip)
	
or from the command line:

	$ git clone git://github.com/densitydesign/raw.git

browse to Raw root folder:

	$ cd raw

install server-side dependencies:

	$ npm install
	
run server:

	$ npm start

Once this is running, go to [http://localhost:4000/](http://localhost:4000/).