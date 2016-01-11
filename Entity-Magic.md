## Macros

    component `name`:    # registers a new component type
      [var block]        # contributes entity fields
      [destructor]       # optional `destroy` proc to call on `delComponent`
      [methods]          # contributes entity methods

    registerComponents() # generates all concrete types and procs

## Types

A distinct concrete type is created for each registered component. Concrete type names are generated of the form: `CVisible`, `CPosition`, etc.

* **ComponentType** Enum containing values for each concrete component type of the form `CTVisible`, and `CTPosition`, etc
* **ComponentSet** set[ComponentType] representing a collection of `ComponentType` values.
* **Entity** Unified component aggregate containing the fields of all registered concrete component types. Features a ComponentSet denoting the active components.

## Procs

* `addComponent(e: Entity, c: T)` overload generated for each concrete component type which applies the fields of the component fields from `T` of `c` onto the entity `e` and updates its `ComponentSet`.
* `delComponent(e: Entity, ct: ComponentType)` aggregate function that switches on `ct` and calls the associated component destructor.