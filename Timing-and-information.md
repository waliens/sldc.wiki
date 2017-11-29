Executing a workflow (or a chain) generates some information. Those information are organized in objects of type `WorkflowInformation` (and `ChainInformation`).

```python
# executing a workflow generates a WorkflowInformation object
workflow_info = workflow.process(image)

# executing a chain generates a ChainInformation object
chain_info = chain.process(image)
```

## WorkflowInformation
The `WorkflowInformation` object gather information about the detected objects and the execution. Objects and their metadata can be iterated:


## ChainInformation



WorkflowInformation(polygons, pred, timing, dispatches=(dispatch_indexes, "dispatch"), probas=(proba, "proba"))