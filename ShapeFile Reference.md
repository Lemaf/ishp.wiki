# class Shapefile
Represents a shapefile. A shapefile is a set of files: .shp, .dbf, .shx and .qix.


#### <a name="options">Options</a>

Name       | Default | Description
-----------|:-------:|---------------------------------------
properties | true    | Feature with DBF content (Object)
geometry   | true    | Feature with geometry field (JSTS Geometry)

#### <a name="callbackStream">Callback Stream</a>

It's a function receive follow arguments:

 * **err** - If a error happen and no invoked again by ishp
 * **feature** - GeoJSON Feature (geometry field is a JSTS Geometry), if no more results feature is null

## Constructor

---

###  ishp.Shapefile(fileName)

**String** *fileName* .shp path

## Methods

---

### crosses(geometry, [options], callback)
See [jsts.geometry.Geometry.crosses](http://bjornharrtell.github.io/jsts/doc/api/symbols/jsts.geom.Geometry.html#crosses)

**jsts.geom.Geometry** *geometry*

**Object**  *options* [See Options](#options)

**callback** _Function_ callback-stream [See CallbackStream](#callbackStream)

---

### contains(geometry, [options], callback)
See [jsts.geometry.Geometry.contains](http://bjornharrtell.github.io/jsts/doc/api/symbols/jsts.geom.Geometry.html#contains)

**jsts.geom.Geometry** *geometry*

**Object**  *options* [See Options](#options)

**callback** _Function_ callback-stream [See CallbackStream](#callbackStream)

---

### intersects(geometry, [options], callback)
See [jsts.geometry.Geometry.intersects](http://bjornharrtell.github.io/jsts/doc/api/symbols/jsts.geom.Geometry.html#intersects)

**jsts.geom.Geometry** *geometry*

**Object**  *options* [See Options](#options)

**callback** _Function_ callback-stream [See CallbackStream](#callbackStream)

---

### isWithinDistance(geometry, [options], callback)
See [jsts.geometry.Geometry.isWithinDistance](http://bjornharrtell.github.io/jsts/doc/api/symbols/jsts.geom.Geometry.html#isWithinDistance)

**jsts.geom.Geometry** *geometry*

**Object**  *options* [See Options](#options)

**callback** _Function_ callback-stream [See CallbackStream](#callbackStream)

---

### searchRecord(filter, iterator, done)

**Function** *filter* function(record, index)

**Function** *iterator* function(feature, index, next)
  * **Object** *feature*
  * **Number** *index*
  * **Function** *next* function(err?), search next feature, with or without error

**Function** *done* function(error?)
  * **Error** *error* if an error

---

### within(geometry, [options], callback)
See [jsts.geometry.Geometry.within](http://bjornharrtell.github.io/jsts/doc/api/symbols/jsts.geom.Geometry.html#within)

**jsts.geom.Geometry** *geometry*

**Object**  *options* [See Options](#options)

**callback** _Function_ callback-stream [See CallbackStream](#callbackStream)
