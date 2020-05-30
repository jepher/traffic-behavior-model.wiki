Car objects consist of three components: perception, data processing, and decision-making. Perception and data processing are handled by the Car.cs script, and the decision-making is handled by a behavior tree.

# Perception
There are two objects that a driver agent needs to perceive: cars in the same lane as the driver and traffic lights. Cars have a perception distance variable that determines how close an object needs to be to affect the behavior of the car. Car perception uses the Unity Physics class.
## Lights
To detect traffic lights, the script uses an OverlapSphere to gather an array of objects around it. It then iterates through the array to find a traffic light affecting the car using the following conditions:
* Detected object is in front of car
* Detected object has a "Light" tag
* Forward vector of detected object is in opposite direction of forward vector of car
* The car has not passed the intersection stopping line (distance to light ≥ intersection width)

Provided the above conditions are met, the detected object is identified as a traffic light that is relevant to the car's decision making and the traffic light object is stored as a variable in the car object.

## Cars
To detect cars, the script uses a RayCast to check directly in front of it. A car is detected using the following conditions:
* Detected object has a "Car" tag
* Forward vector of detected object is in the same direction of forward vector of car
* There is no red light separating the detected object from the car

If the above conditions are met, the detected object is identified as a leader car of the current car and the leader car object is stored as a variable in the current car object. In the simulation, leaderless cars are red and follower cars are blue. 

A car must also be able to detect cars on the road perpendicular that are blocking its path. This can happen at intersections, for example, if a car on the perpendicular road is running a red light. Detection for these cars again uses an OverlapSphere. The driver checks for incoming cars predictively using the following conditions:
* Detected object has a "Car" tag
* Forward vector of detected object is perpendicular to forward vector of car
* Detected car is not able to stop before closing the horizontal distance to the current car

If the above conditions are met, the carBlocking variable inside the current car object is marked as true.

# Data Processing
Car objects continuously compute the following variables based on their current state:
* Stoppable distance: minimum distance required to stop, based on current velocity and max deceleration
* Reaction distance: how far ahead a car should be to be considered a leader, based on current velocity and has a minimum value of 100
* Gaps: calculate distance to traffic lights and leaders, if they are detected
* Leader-follower variables (gap_desired, velocity_safe, velocity_desired), if a leader is detected 

# Decision Making
All data saved or computed in the perception and data processing stages are packaged into a Data object to be used as input for the [behavior tree](https://drive.google.com/file/d/1L-zrJztIYT_t2g3_d8Y4-7g9I6L8xqLR/view?usp=sharing). The behavior tree has four primary subtrees: inching behavior, traffic light behavior, leaderless behavior, and follower behavior. The following is a summary of the decision making process.

## Inching Behavior
A car inches forward to close the gap with a stationary object. This happens when a car stops too early for a red light or for a leader car. Car objects have an isInching variable to indicate if they are in the inching behavior. The initial condition to activate the inching behavior is for the car to stop moving, and then it checks if it should move forward any more. For follower cars, this isInching is true when the distance to the leader is greater than the preferred stop gap and there is a red light detected. For leaderless cars, isInching is true when the distance to the traffic light is greater than the preferred stop gap. Once isInching is true, the car follows the inching behavior until the above conditions are no longer true, in which case isInching becomes false. In the inching state, the car simply accelerates if it is under the inching velocity and decelerates if it exceeds it. After a car finishes inching (distance = stop gap), its velocity is still at the inching velocity and will rely on the other branches to decelerate, causing the driver to slightly pass the stop gap.  

## Traffic Light Behavior
A traffic light is detected.
### Red light
If it is possible to stop in front of the light (distance to light ≥ stoppable distance), decelerate. However, if the car is a follower, an additional check must be made to see if (distance to leader) - (preferred stop gap) < (stoppable distance) or if the leader is not moving. If either is true, the car should decelerate to increase to stop for the leader instead of the light. Otherwise, decelerate to stop for the light.
If it is not possible to stop in front of the light, the driver has no choice but to pass it, in which case it accelerates in order to beat the oncoming traffic. 
### Yellow light

### Green light
Check if the car's velocity is under velocity_inching (5 m/s), which indicates that the light just turned green and the car just started moving. If the light just turned green, the car must check if any stragglers are trying to cross the intersection from the perpendicular road simply by checking the car object's carBlocking variable. If there is a car blocking the road, then decelerate and wait for them to cross. If the path is clear and the light is green, then exit out of the traffic light behavior and proceed to the leaderless behavior (other than after the light just turned green, a green light does not affect driver behavior). 

## Leaderless Behavior
If a car has no leader, it enters the leaderless behavior subtree and only has to stay under the speed limit. If it is under the speed limit, accelerate. If it is at the speed limit, cruise. If it is over the speed limit, decelerate. 

## Follower Behavior
See [this research paper](https://ieeexplore.ieee.org/document/1520219) for summary of leader-follower scheme.
