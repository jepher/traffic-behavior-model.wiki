Each simulation instance consists of 3 components: cars, the main road, and intersections.

# Cars
The simulation begins with only the cars on the main road (instantiated manually). One of these cars is the "main car" and will have the camera attached to it, which will follow it from directly above as the simulation runs. Cars on other roads are spawned in by a spawner. Each car has attached to it a Car.cs script which handles all perception and internal variable calculations, as well as a behavior tree that uses the data derived from the script to perform decision-making regarding traffic lights and other cars on the road.

# Main Road
This is the road the car with the camera attached travels on. The main road has an IntersectionManager.cs script that controls intersection spawning. Perpendicular roads are spawned onto the main road, creating the intersections. Intersections are created at runtime and the locations can be set in the script. The script also has car spawners that instantiate cars on the two sides of the main road. Cars on the main road are only spawned a certain distance ahead of the main car to save system resources. Cars spawned on the side of the main car will continue driving until they reach the end of the main road. Cars spawned on the other side of the main car will be deleted once they are outside of the view of the camera. 

TODO: Figure out how to control car spawning rate on the main road so that cars do not crash (when previously spawned cars are held up at a traffic light, the available stopping distance for each subsequently spawned car decreases until it is not physically possible for a spawned car to stop without crashing). Possible solutions: 
* Increments how far ahead of the main car to spawn as number of existing cars increases
* Limit how many cars can be on the road at once

# Intersections
Intersections are created by roads perpendicular to the main road. Each intersection has a set of 4 traffic lights at the center, and one car spawner at each of its ends (one for each side of the road). 
## Traffic Lights
Each set of traffic lights has two lights directing traffic on the main road and two lights directing traffic on the perpendicular road. The traffic lights are controlled by the Intersection.cs script, which changes the light colors based on a set interval. 
## Car Spawner
Car spawners are responsible for adding traffic at intersections. They are controlled by the Spawner.cs script, where the maxSpawnDelay and minSpawnDelay variables are set to create randomized spawning intervals. The spawner keeps track of how many cars are on the road and keeps it below a certain limit (which can be set in the spawner script) to prevent overcrowding due to road size and capacity limitations. The destination of a spawned car is the opposite end of the road, and each car GameObject is destroyed once they reach it so that more cars can be created. Cars only spawn if the vertical distance from the main car to the perpendicular road is within a certain distance so that only roads that are in view of the camera are spawning cars.