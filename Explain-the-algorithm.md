# NodeData algorithm : 
The algorithm performs one vertex with no connection yet to the graph all this in o(1)

# EdgeData algorithm
The edge algorithm creates an edge and allows you to do all the actions listed in the complications of o(1)

# Dgraph algorithm
The Dgraph algorithm uses hashMap data structures with each vertex set as the key value and all edges connected to it also in an internal hashMap.
The algorithm allows the entry and exit of a vertex in O1 without any search except by the ID value
The algorithm also allows edge insertion and expense in O1 without the need to search but only at the entrance to the vertex HashMap and then to the inner HashMap of the edge
The algorithm has the option of returning all vertices as ArrayList in O1's complexity and also has the same option for returning all edges as well as returning a data structure that saves all edges connected to a particular vertex

# Algo Graph algorithm
- isConnected : 
The algorithm initially checks all the vertices that are close to it and sees if they can reach everyone, then the next vertex checks whether they can reach everyone and so on until the last vertex
If every vertex is able to connect to everyone returns a positive value

- shortestPathDist : Checks the shortest way from apex to apex and returns an int value, where the same value is the trip between edges. The algorithm uses the Diaxtra source algorithm
The algorithm performs the Diaxtra algorithm with some enhancement so that each time it asks who the smallest side is and so updates until it reaches its side this algorithm's complexity is O [N] best case
And at worst it will be O [N^2]

- shortestPath : Checks the shortest way from apex to apex and returns an int value, where the same value is the trip between edges. The algorithm uses the Diaxtra source algorithm ,The algorithm returns the short path between a vertex and a vertex when it returns a node_data LIST
The algorithm uses the previous algorithm only to update the route it has passed, then the algorithm reverses all of the route's ribs and repeats the way it passed by the values ​​of the weight of each vertex so that it continues traveling until it reaches its destination vertex and returns the route visited this complex is o[n]

- TSP - travel salesman : The algorithm gets a list of the vertices to pass through, the algorithm returns the shortest way to go through all the vertices, and stay the shortest time from place to place , The algorithm returns a list of vertices that are its overall trajectory
The algorithm initially goes over the first vertex and then looks for a vertex that is closest to it, then uses the short-path algorithm and follows it from the path away when it arrives looking for the next vertex closest to it and so on until visiting the entire list given in the function, the algorithm does it well. O[N] and with poor complications of O[N^2]