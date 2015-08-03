# qix format (*NEW format*)

* Structure of qix quadtree file.

```c
Header {
    signature: char[3] = {"S","Q","T"},
    bOrder: char, // 0 - Native, 1 - Little Endian, 2 - Big Endian
    version: char, // mapserver write 1
    reserved: char[3], // mapserve use {0,0,0}
    numShapes: int32,
    maxDepth: int32
}
```

* Structure of qix node (record).

```c
Node {
    offset: int32,
    xmin: double,
    ymin: double,
    xmax: double,
    ymax: double,
    numShapes: int32,
    ids: int32[numShapes],
    numSubNodes: int32
}
```
