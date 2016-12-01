Welcome to the drone-commander wiki!

Online Resources
----
These are what I've used (so far) to aid in the development of this game  
- *JavaScript* https://developer.mozilla.org/en-US/docs/Web/JavaScript
- *React* https://facebook.github.io/react/docs/hello-world.html
- *StackOverflow* http://stackoverflow.com (who doesn't) - more specifics links as they come along
- *Line Intersections* http://www.geeksforgeeks.org/check-if-two-given-line-segments-intersect/

Timeline
----
- Create React App using create-react-app: **Complete 28-NOV-16**  
- Setup Vim for JSX: **Complete 28-NOV-16**  
- Create Point class with 2D vector helper functions: **Complete 28-NOV-16**  
- Create base GameObject class: **Complete 28-NOV-16**  
- Get Canvas set up and GameObjects updating and drawing: **Complete 28-NOV-16**  
- Implement basic 'smooth' movement for the player-controlled GameObject: **Complete 29-NOV-16**  
- Create base Drone class - extended from GameObject - Player controlled:  **Complete 29-NOV-16**  
- Create Bullet class - extended from GameObject: **Complete 29-NOV-16**  
- Implement Drone fire rate and shooting Bullets: **Complete 29-NOV-16** 
- Create GitHub repo: **Complete 29-NOV-16**  
- Create a Shape class to replace Point array in GameObject:  **Complete 30-NOV-16**  
- Create PlayerDrone class - move player-specific code from Drone: **Complete 30-NOV-16**  
- Refine Shape class - add handy static methods - implement scaling: **Complete 01-DEC-16**  
- Create GameWorld class - Prepare for management of all game objects: **Complete 01-DEC-16**  
- Create ShapeHelper class - added static methods for aiding collision detection: **Complete 01-DEC-16**  
- Begin collision detection system prototype: **Complete 01-DEC-16**  

Work Orders
----
- Move all GameObject management to the GameWorld class
  * Implement adding and removing objects to and from the GameWorld
  * Implement object awareness in GameWorld
- Implement a prototype for the collision detection system