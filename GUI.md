# explanation:
The gui we created brings a user interface that shows him all the options, shows the full realization of the graph, and shows all the algorithm options and the user's journey while using the algorithm as the shortest way from one place to another, the short way between passing some vertices.

# function of the gui :

## File:
- Save(ctrl+s): Saves the file to a file in the game folder Saves the file as a format CSV

- Load(ctrl+l):Loads files saved by the same format

## Algo : 
- shortestPathDist :
Checks the shortest way from apex to apex and returns an int value, where the same value is the trip between edges. The algorithm uses the Diaxtra source algorithm 


- shortestPath :
Checks the shortest way from apex to apex and returns an int value, where the same value is the trip between edges. The algorithm uses the Diaxtra source algorithm ,The algorithm returns the short path between a vertex and a vertex when it returns a node_data LIST

- TSP - travel salesman :
The algorithm gets a list of the vertices to pass through, the algorithm returns the shortest way to go through all the vertices, and stay the shortest time from place to place , The algorithm returns a list of vertices that are its overall trajectory

## Action:
- AddNode - Can add a rib by writing points x, y
- AddNodeMouse - Add Node By clicking
addEdge - add edge by send the src and the dest 
remove node/edge - remove by the src dest or the x,y
 

## Example of the gui:
- Normal graph without any algorithm changes

<img width="525" alt="‏‏לכידה" src="https://user-images.githubusercontent.com/55833857/71784564-6a9b1080-2ffd-11ea-84bc-5063b5e6d692.PNG">

- A window view that comes out in each action, this is that of the TSP algorithm where it returns the results of all the vertices it visited

<img width="524" alt="‏‏לכי2דה" src="https://user-images.githubusercontent.com/55833857/71784569-72f34b80-2ffd-11ea-987b-b70b2b7ba082.PNG">

- As a fire they run an algorithm that goes and needs the way it goes, the road will turn green and draw a small truck (the postman) to draw where the route we came

<img width="523" alt="‏‏לכ2222ידה" src="https://user-images.githubusercontent.com/55833857/71784574-7b4b8680-2ffd-11ea-8052-4916a92554e9.PNG">
