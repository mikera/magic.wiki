All computation within Magic takes place within a [[Context]].

A context has the following properties:
- Contains an immutable mapping from namespaced [[symbols]] to [[slots]] that contain node definitions
- Maintains a dependency graph between node definitions in the context
- Allows the values of slots to be computed lazily when required

As contexts are immutable, updating a definition within a context must create a new context. If any slots within the context depend upon the new definition, and computed values are invalidated and will be re-computed using the new definitions when required.