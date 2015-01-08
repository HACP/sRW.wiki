The synthetic network is generated using a power-law distribution for the number of neighbors or degree of the nodes. The input parameters of the distribution are the minimum and maximum number of nodes and the exponent of the distribution alpha. For a given number of nodes in the network the frequency of the degree distribution is generated as:

    V = [] 
    
    for i in range(Nodes):
        y = random.random()
        x = pow((pow(x1, alpha + 1) - pow(x0, alpha + 1))*y + pow(x0, alpha + 1), 1./(alpha + 1))
        V.append(int(math.floor(x)))
    
Next a pair of nodes is chosen randomly and they are connected with an edge. This process is repeated until all nodes have the determined degree. Nodes with no connections are discarded.

The functions used in the construction of the network are contained in GenerateNetworklib.py