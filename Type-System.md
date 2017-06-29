# Magic Types

Quick overview of the Magic type system - WIP

## Overview of available types

This is a rough sketch of the types we would like to implement in the magic type system.

### Built-in types

* **Any** - the universal type, i.e. all values are an instance of this type.
* **None** - the empty type, i.e. no values are an instance of this type.
* **Null** - the type of a null value.

### Parameterised type constructors

These type constructors are functions that take other Types as arguments.

* **(U a b)** - union of types a and b
* **(N a b)** - interesection of types a and b
* **(Sum a b)** - disjoint union of types a and b, i.e. a tagged union.
* **(Sequence a)** - type of a sequence of elements, all of type b

### Structural Types

* **Records** - typed maps with specified keys and value types 
* **[a b c]** - Tuples of specified types

### Dependant type constructors

* **(Pred int?)** - Type of all values that satisfy the predicate `int`
* **(ExactCount n)** - type of all collections that have exactly n elements
* **(Shape [n m])** - type of arrays that have shape `[n m]`

These types cannot, in general, probably cannot be reasoned about at compile time since they may contain arbitrary code. However it may be possible to specify some inferences, e.g. `(ExactCount n)` must refer to a counted collection.

### JVM host types

Magic provides seamless interoperability with the host type system, including knowledge of inheritance hierarchies

* **(Class java.lang.String)** - type of values that are of the class `java.lang.String`
* **(Interface java.util.List)** - type of values that implement the interface `java.lang.String`
