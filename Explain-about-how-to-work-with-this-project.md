# class NodeData
Represents a single vertex in the graph receives an id and receives the point it sits on in the graph (x, y).
To create a new node you need to provide 3D Point or just put 3 points. 
Example 1:
Point3D p = new Point3D (1,2,3)
NodeData n = new NodeData(p)
Example 2:
NodeData n = new NodeData(1,2,3)

Each Node have a unique key, *who created only after adding the node to a graph!*
Each vertex in the graph represents a road intersection in a graph that stabilizes a road system

# class EdgeData
This class implements edge_data. the class represents edge on the graph.
and Represents a one-way or two-way road by the description above , Need two to create an edge
To create a new edge you need to provide 2 keys on the graph and weight.
The weight represents the time it takes to move along the way
Example:
EdgeData d = new EdgeData(1,2,50)

# class Dgraph
This class implement graph. the class represent graph.
A graph can contains node_data and edge_data.
Represents a full graph with vertices and edges, with each graph describing a road system ת Where each vertex is a road intersection and each edge is the road
The main function in the class is - addNode and connect.
addNode - just add node to the graph, and defines a unique key to the node.
connect - connect two nodes with edge.
## how to use with Dgraph
addNode - To add a vertex simply send a vertex by creating it like we saw above, after we create it just add it by the add function
addEdge - To add an edge we first want to use the connect function we will send two INT values ​​which are the source and destination
## Example: 
 ### MakeNode
 NodeData n = new NodeData(4,4,4);
 NodeData n2 = new NodeData(4,6,3);
 ### Add the Nodes to the graph 
  DGraph p = new DGraph();
  p.addNode(n);
  p.addNode(n2);

# class Graph_Algo
The class has several algorithms, which are implemented on a graph.
The algorithms are:
 1. init - one from existing graph, the second from file. (using sterilizable)
 2. save - save the graph to file, also using sterilizable.
 3. isConnected - return boolean value. check if the graph is eligible.
 4. shortestPathDist - return the shortest distance between two nodes on the graph. the user needs to provide keys.
 5. shortest path - Returns a list of nodes that need to be traversed from the src to the dest in the shortest way.
 6. TSP (Travel salesman) - Like shortestPath, but from few nodes (not just two). The user need to provide list of 
    node_data.