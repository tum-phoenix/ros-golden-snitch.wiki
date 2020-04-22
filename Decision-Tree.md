# Decision Tree
## Input (filtered -> noise):
1. Distance of the distance sensors -> 8 sensors
2. Human info ->  distance, horizontal angle and vertical angle
## Cases:
1. No human detected:
 * human info fails to detect human 
 * Start to search for human -> OPEN!!!
2. Human is close:
 * fly back
 * check walls -> use range sensor **node** information -> avoid walls
3. Human far away:
 * center human in image