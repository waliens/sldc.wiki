Sometimes, it is more efficient to define a multi-stage procedure to detect objects, particularily in large images. For instance, one might want to detect large objects at low resolution with a first algorithm and then, apply a second algorithm at higher resolution to detect objects contained in the previously detected ones. 

This algorithm chaining is possible in SLDC. In particular, given that a `Workflow` was implemented for all steps of the chaining, they can be assembled using a `WorkflowChain`. A `WorkflowChain` requires the following components to be defined:

- a first `Workflow` to extract a first set of objects
- a set of `WorkflowExecutor` and `PolygonFilter` (one pair for each step following the first)

## `PolygonFilter`

## 