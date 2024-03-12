This page lists possible **extensions to PG format** probably not to be included in version 1.0.0:

### hyper-edges

Some formats (GraphML, GXL) support multi-edges also known as hyper-graphs: a muti-edge allows to connect more than two nodes.

Possible syntax in PG format:

~~~
<< a b c >> :e key:value  # hyperedge connecting a,b,c with label e and property
~~~

Possible syntax in PG-JSON(L)

~~~json
{
  "connects": [ "a", "b", "c" ], "labels": [ "e" ], "properties": { "key": [ "value" ] }
}
~~~

### nested graphy

Graph hierarchies are 