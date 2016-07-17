The ultimate goal of the project is to come up with system that can move from fixed point to any point in an indoor setting
Essentially there are 2 challenges
1. Building a model of indoor boundaries
2. Move from point A to a user defined point B using indoor model

1. Modeling the indoor boundaries
The current thought is to use shapely python library to create shapes of obstacles and persist them. Later shapely model can be used to get plan for moving from point A to point B

2. Movement
There are 2 parts to the movement
a. Movement plan construction
The shapely model can be used to determine the best way to move from point A to point B. This has some challenges like determination of current position via triangulation mechanism
b. Obstacle detection and avoidance
Even while moving in a predetermined path there might be new obstacles in the path. We should detect it and avoid it while still making progress towards point B
