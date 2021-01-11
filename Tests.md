## computer configuration
>*Operation system:* Microsoft Windows 10 HOME
>>RAM Memory: RAM 8GB
>>>Processor: Intel(R) Core(TM) i5-8265U @ 1.6GHz,  3 Core(s)

![](https://github.com/Guppi4/Ex3_python/blob/main/Java.jpeg?raw=true)
# Java test
|  | Nodes:10  Edges:80  | Nodes:100 Edges:800 | Nodes:1000 Edges:800  | Nodes:10000 Edges:8000  | Nodes:20000 Edges:160000  | Nodes:30000 Edges:240000 |
| --- | --- | --- | --- | --- | --- | ---|
| shortest_path | 0.004 s| 0.01 s | 0.026 s|0.125 s | 0.135 s|0.129 s |
| connected_component | 0.003 s |0.007 s |0.06 s |0.9 s |1.7 s |3.61 s |
| connected_components | 0.002 s |0.001 s |0.064 s |1.12 s |2.75 s |3.48 s |


![](https://github.com/Guppi4/Ex3_python/blob/main/3.jpg?raw=true)
# Python test
|  | Nodes:10  Edges:80  | Nodes:100 Edges:800 | Nodes:1000 Edges:800  | Nodes:10000 Edges:8000  | Nodes:20000 Edges:160000  | Nodes:30000 Edges:240000 |
| --- | --- | --- | --- | --- | --- | ---|
| shortest_path | 0.0 s| 0.0 s |0.002 s|0.054 |0.104 s|0.083 s |
| connected_component | 0.0 s  |0.00099 s |0.033 s |2.56 s |11.248 s  |27.10 s |
| connected_components | 0.007 s |0.004 s  | 0.066 s |3.551 s  |14.772 s  |33.27 s  |



![](https://github.com/Guppi4/Ex3_python/blob/main/networkx_project_page_banner_450x254_0.png?raw=true)
# Networkx test
|  | Nodes:10  Edges:80  | Nodes:100 Edges:800 | Nodes:1000 Edges:800  | Nodes:10000 Edges:8000  | Nodes:20000 Edges:160000  | Nodes:30000 Edges:240000 |
| --- | --- | --- | --- | --- | --- | ---|
| shortest_path | 0.0 s| 0.0 s |0.003 s|0.069 s | 0.105 s|0.139 s |
| connected_components | 0.0 s |0.0009 s |0.06 s|0.073 s |0.165 s |0.272 s |
