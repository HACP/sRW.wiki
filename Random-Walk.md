The random walks (RM) studied in this project are:

* Standard RM: the subsequent node is chosen randomly with equal probability from the neighbors of the previous node.
* Supervised RM - order: the subsequent node is chosen randomly from the set of neighbors of the previous node favoring nodes with high connection degree.
* Supervised RM - k shell: the subsequent node is chosen randomly from the set of neighbors of the previous node favoring nodes located in higher k-shells

The random walk starts in a randomly chosen node and the agent will stop when all the nodes (or in some cases a large fraction of the nodes) have been visited. 
