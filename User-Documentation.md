# Graphworks User Documentation

## Installation 

`pip install graphworks`


## Instantiate a Graph instance

```python

from graphworks.graph import Graph

 json_graph = {"label": "my graph", "edges": {"A": ["B"], "B": []}}
 graph = Graph("my graph", input_graph=json.dumps(json_graph))
```