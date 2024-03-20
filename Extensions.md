This page lists possible **extensions to PG format** probably (?) not to be included in version 1.0.0:

### Edge IDs

Some graph formats require or allow edges to have their own identifiers. Addition is easy in PG-JSON(L) but edge ids in PG format but syntax in PG format is an open issue.

Discussion at https://github.com/orgs/pg-format/discussions/34

### Hypergraphs

Some formats (GraphML, GXL) support multi-edges also known as hyper-graphs: a muti-edge allows to connect more than two nodes.

Possible syntax in PG format (but there may be other ways as well):

~~~
<< a b c >> :e key:value  # hyperedge connecting a,b,c with label e and property
~~~

Possible syntax in PG-JSON(L)

~~~json
{
  "connects": [ "a", "b", "c" ], "labels": [ "e" ], "properties": { "key": [ "value" ] }
}
~~~

### Pathes

Not sure whether this is an addition to the data model or just syntax shortcut to write multiple edges with same labels and properties:

~~~
a -> b -> c -> d :follows
~~~

### Reverse direction

No change to data model but pg syntax. Allow reverse direction, as known in Cypher but not allowed in most other graph formats:

~~~
a -> b
b <- a # equivalent
~~~

### Hierarchies

Some formats (GraphML, GXL, Dot...) support graph hierarchies or subgraphs.

Possible syntax in PG JSON:

~~~
a -> {
  b
  c -> d
}
~~~

or

~~~
a {
  b
  c -> d
} 
~~~

### Graph attributes

Some formats support graphs having properties also known as attributes. Possible syntax:

~~~
: tile: "example graph"
  created: 2014

a
b -> c
~~~

Discussion: https://github.com/orgs/pg-format/discussions/31

### Data types

Values could have an additional data type

~~~
a :person born:"2000"@year
~~~

### Queries or templates

An expression in parenthesis could be used as identifier, label, property, value:

~~~
(a:person) -> (b:person) # get all edges between two nodes of label "person" 
~~~

### Node labels/properties within in path

Just an idea for PG syntax extension:

~~~
(x :person) -> (y: person) :friend
~~~

as shortcut für

~~~
x :person
y: person
x -> y :friend
~~~