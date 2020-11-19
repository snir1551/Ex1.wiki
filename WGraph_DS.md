

WGraph_DS() - default constructor

WGraph_DS(weighted_graph wgraph) - copy constructor

node_info getNode(int key) - return the node_info by the key

boolean hasEdge(int node1, int node2) - return true iff exist edge between node1 to node2

double getEdge(int node1, int node2) - if has edge between node1,node2 return the weight else return -1

void addNode(int key) - add a new node to the graph with the given key.

void connect(int node1, int node2, double w) - Connect an edge between node1 and node2, with an edge with weight >=0

Collection<node_info> getV() - This method return a pointer for a Collection representing all the nodes in the graph.

Collection<node_info> getV(int node_id) - This method returns a Collection containing all the nodes connected to node_id

node_info removeNode(int key) -Delete the node (with the given ID) from the graph and removes all edges which starts or ends at this node.

void removeEdge(int node1, int node2) - Delete the edge from the graph

int nodeSize() - return the number of vertices (nodes) in the graph.

int edgeSize() - return the number of edges (undirectional graph).

int getMC() - return the Mode Count - for testing changes in the graph.