WGraph_Algo() - default constructor

WGraph_Algo(weighted_graph g) - copy constructor

void init(weighted_graph g) - initialize the graph with the given graph in the parameter

weighted_graph getGraph() - return the underlying graph of which this class works

weighted_graph copy() - return the deep copy of the graph

boolean isConnected() -  true if and only if (iff) there is a valid path from EVREY node to each other node

double shortestPathDist(int src, int dest) - returns the length of the shortest path between src to dest , if no such path --> returns -1

List<node_info> shortestPath(int src, int dest) - returns the the shortest path between src to dest - as an ordered List of nodes: src--> n1-->n2-->...dest
                                                  if no such path --> returns null

boolean save(String file) - Saves this weighted (undirected) graph to the given file name
                            return true iff the file was successfully saved

boolean load(String file) -

HashMap<Integer, node_info> dijkstra(node_info node) - 
