# ishp

---

A spatial indexed ([qix](Qix Format) quadtree) Shapefile reader

ishp uses qix quadtree, you can use [mapserver](http://mapserver.org/utilities/shptree.html) or [Quantum GIS](http://www.qgis.org/) to create a qix file.

* Example:

```js

var ishp = require('ishp');

var brazil = new ishp.ShapeFile('brazil.shp');

brazil.intersects(geometry, function(err, feature) {
  if (err)
    console.error(err);
  else if (feature) {
      // do something
  } else {
    // end!
  }
});
```
---
## References
* [ShapeFile](ShapeFile Reference)
* [Qix](Qix Format)
