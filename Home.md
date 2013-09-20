**Raw** is a bla bla bla..

##Resources

* [[Tutorials|Tutorials]]
* [Raw on Google Group](https://groups.google.com/raw)
* [Visual Models](/densitydesign/raw/tree/master/public/charts)
* [Release Notes](/densitydesign/raw/releases)

## Browser Support

Raw supports so-called “modern” browsers, which generally means everything _except_ IE8 and below. D3 is tested against Firefox, Chrome (Chromium), Safari (WebKit). IE9 still has some bugs.

## Installing

Download the latest version here:

* <https://github.com/densitydesign/raw/zipball/master>

Or, from the command line:

```bash
git clone git://github.com/densitydesign/raw.git
```

When using locally, note that your browser may enforce strict permissions for reading files out of the local file system. **To avoid problems you must have a local web server.** For example, you can run Node.js server.

browse to Raw root folder: 

    cd raw/

install Raw's dependencies:

    npm install

run server:

    node raw.js

Once this is running, go to <http://localhost:4000/>.