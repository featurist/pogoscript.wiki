An experiment in using Source Maps, mapping compiled javascript back into the original source file (coffee, pogo, unminified js, etc.)

1. `brew install closure-compiler`
2. Write some js into `afile.js`
3. `closure --create_source_map 'afile.js.map' --source_map_format V3 afile.js > afile.min.js`
4. Add the line `//@ sourceMappingURL=afile.js.map` to the bottom of `afile.min.js`. I have no idea why the closure compiler doens't do this for you.
4. Write a HTML page that loads `afile.js.map`
5. Point your browser (Firefox or Chrome) at the html page.
6. Go to the browser debugger, open the settings and enable source maps.
7. Check out the error in the console, it should be pointing to a source location in `afile.js`.

There's a node.js module for reading and writing source maps here: [https://github.com/mozilla/source-maps](https://github.com/mozilla/source-maps)
