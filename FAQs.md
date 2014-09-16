If you have questions and you can’t find an answer here, please go to our [Google group](https://groups.google.com/forum/#!forum/densitydesign-raw), check if someone has the same problem or open a new topic. If your problem is really that big or urgent, please contact us at <raw@densitydesign.org> and we will look into it as soon as possible.

###What format should I use for my data?

RAW works with tabular data (i.e. information which is possible to record or track in a spreadsheet). There are many ways you can upload your data in RAW:

- **Dropping a plain text file** containing [delimiter-separated values](http://en.wikipedia.org/wiki/Delimiter-separated_values) such as .csv or .tsv. File extension does not matter, as long as you use one of these delimters: comma, semicolon, tab or colon.
- **Copying and pasting your data from a spreadsheet** (e.g. Microsoft Excel, Google Docs, Apple Numbers...) or a text file. This is particularly helpful when you do not want to (or can not) export your data any time you change it or when you want to use only specific columns.
- **Typing your data** directly into the text area. While it is unlikely to use this option, it can be useful for editing your data.

See the [sample datasets](https://github.com/densitydesign/raw/tree/master/data) as examples of valid data formats.

###What about json, xml or other formats?

We do not currently support JSON or XML format. Sorry about that.

###Why can't I find pie charts, histograms or line charts on RAW?

Well, we focus on those layouts you can not (easily) create with other tools. However, if you REALLY want pie charts, you can visit this [link](http://lmgtfy.com/?q=how+to+do+pie+charts+in+illustrator).

###RAW says there is something wrong with my data

There can be many reasons why RAW cannot parse your data. However, most of the time, the problem is related to a mismatch between the delimiters in your header (first row) and the other lines. In general, copying and pasting data from your spreadsheet software is the best way to have clean data. If the error is related to a specific line, please check that line and be sure everything is fine.

Sometimes, you want to use the delimiter char as a literal instead of splitting columns. If this is the case, you can do that by double quoting the value. Let's see an example:

```
First name, Age
John Doe, 26
Mark Smith, Jr., 34
Steve White, 53
```

In the example above the value `Mark Smith, Jr.` will cause an error, since it includes the delimiter char (the comma) as a literal. If you want to use the comma in that way, you should double quote the value (RAW will remove the quotes from the value and you will not see them in your visualization):

```
First name, Age
John Doe, 26
"Mark Smith, Jr.", 34
Steve White, 53
```

If you have any trouble, please ask the [Google group](https://groups.google.com/forum/#!forum/densitydesign-raw).

###Is there a limit in terms of data size?
Well, it depends mostly on your browser and your machine configuration, however, yes, if you are crashing the browser, it is too much data.

###Does RAW store my data?

Nope. RAW is a web app but your data are not sent or stored anywhere. Feel safe to use confidential data because they will stay on your computer, even when using our online version. However, if it makes you more comfortable, you can always download and run RAW locally. See [here](https://github.com/densitydesign/raw#installation) to know how.

###Can I edit the visualizations?

Yes, it’s really simple. You can export the visualization in vector format (SVG) and open it with any vector graphics editor (e.g. Adobe Illustrator, Sketch, Inkscape, …).

###Can I embed a visualization in my website?

Sure, RAW works with svg format, so you can just copy and paste the code you find at the bottom of the app into any HTML page to embed it.

###Can I add new charts?

Definitely! RAW is intended to be open and extensible so you can add your custom charts or edit the ones already available. See the [Developer Guide](https://github.com/densitydesign/raw/wiki/Developer-Guide) for more information.

###Hey, I found a bug, how can I report it?

Great! You found one! We’d love to know more about it. Open a new [issue](https://github.com/densitydesign/raw/issues) here on GitHub or create a new topic on our [Google group](https://groups.google.com/forum/#!forum/densitydesign-raw) and we will look into it as soon as possible. Thanks!

###Can I publish the visualizations I do with RAW?

Of course! You are completely free to share, publish and modify the visualizations produced with RAW. We would appreciate if you share with us your amazing work done using RAW.

###Should I credit RAW or you, guys?

Not really… But it would be really nice of you to credit RAW and add a link to the [official website](http://raw.densitydesign.org). Anyway, we remind you that RAW is released under the [LGPL License (v3)](https://github.com/densitydesign/raw/blob/master/LICENSE). While this is less relevant if you use RAW as it is, it becomes more important to respect all the [terms and conditions](https://github.com/densitydesign/raw/blob/master/COPYING.LESSER) of the License when you modify RAW's code. Please, do not hesitate to [contact us](mailto:raw@densitydesign.org) if you have any doubts about this matter.

###Who made RAW?

RAW has been designed and developed by [Giorgio Caviglia](http://www.giorgiocaviglia.com), Michele Mauri, Matteo Azzi and Giorgio Uboldi at the [DensityDesign Research Lab](http://www.densitydesign.org) at the Politecnico di Milano.
