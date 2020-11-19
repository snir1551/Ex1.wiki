Welcome to the Ex1_OOP wiki!

here, you can find explanation for the methods for class WGraph_DS and WGraph_Algo


tutorial for the user:

build simple graph save him and load him:

weighted_graph graph = new WGraph_DS();
graph.addNode(1);
graph.addNode(2);
graph.addNode(5);
graph.connect(1,5,7);

weighted_graph_algorithms graph_algo = new WGraph_Algo(graph);
graph_algo.save(filename);


weighted_graph newGraph = new WGraph_DS();
weighted_graph_algorithms newGraph_algo = new WGraph_Algo(graph);
newGraph_algo.load(filename)







