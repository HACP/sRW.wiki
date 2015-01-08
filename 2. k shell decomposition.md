The k-shell decomposition is a robust way to identify the most effective spreaders of information in a network. 

The procedure can be summarized as: 

1. Trim all nodes with the lowest degree k_int
2. Trim all nodes with degree lower or equal than k_int
3. Label all trimmed node as k-shell k_s = k_int
4. Repeat 1, 2 and 3 until all nodes have degree 0

This method gives an unique k_s value to each node and the network can be represented such that the innermost nodes have smaller k_s value and larger k_s values are located in the outer layers,

