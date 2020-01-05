# class NodeData
This class implement node_data. the class represent node on the graph.
To create new node you need to provide 3D Point or just put 3 point. 
Example 1:
Point3D p = new Point3D (1,2,3)
NodeData n = new NodeData(p)
Example 2:
NodeData n = new NodeData(1,2,3)

Each Node have a unique key, *who creater only after adding the node to a graph!*

# class EdgeData
This class implement edge_data. the class represent edge on the graph.
To create new edge you need to provide 2 keys on the graph, and weight.
Example:
EdgeData d = new EdgeData(1,2,50)

# class DGraph
This class implement graph. the class represent graph.
A graph can contains node_data and edge_data.
The main function in the class is - addNode and connect.
addNode - just add node to the graph, and defines a unique key to the node.
connect - connect two nodes with edge.

# class Graph_Algo
The class has several algorithms, which are implemented on a graph.
The algorithms are:
 1. init - one from exist graph, the second from file. (using serilazible)
 2. save - save the grapg to file, also using serilazible.
 3. isConnected - return boolean value. check if the graph is eligible.
 4. shortestPathDist - return the shortest distance between two nodes on the graph. the user need to provide to keys.
 5. shortestPath - Returns a list of nodes that need to be traversed from the src to the dest in the shortest way.
 6. TSP (Travel sales man) - Like shortestPath, but from few nodes (not just two). The user need to provide list of 
    node_data.