Welcome to the drone-commander wiki!

Online Resources
----
These are what I've used (so far) to aid in the development of this game  
- *JavaScript* https://developer.mozilla.org/en-US/docs/Web/JavaScript
- *React* https://facebook.github.io/react/docs/hello-world.html
- *StackOverflow* http://stackoverflow.com (who doesn't) - more specifics links as they come along
- *Line Intersections* http://www.geeksforgeeks.org/check-if-two-given-line-segments-intersect/
- *HTML Canvas Touch* https://developer.mozilla.org/en-US/docs/Web/API/Touch_events
- *Rotate Point* http://stackoverflow.com/questions/2259476/rotating-a-point-about-another-point-2d
- *Angle to Vector* http://stackoverflow.com/questions/18851761/convert-an-angle-in-degrees-to-a-vector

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
- Move all GameObject management to the GameWorld class: **Complete 03-DEC-16**  
  - Implement adding and removing objects to and from the GameWorld: **Complete 03-DEC-16**  
- Create CONSTANTS to be used throughout the game **Complete 03-DEC-16** 
- Implement a prototype for the collision detection system **Complete 08-DEC-16**  
- Create basic movement pattern for enemies **Complete 09-DEC-16**  
  * Sine wave pattern with varying amplitudes **Complete 09-DEC-16**  
  * Circular but still moving forward - varying radius **Complete 09-DEC-16**  

Work Orders
----
- Implement object shape-shifting
- Decide on environmental theme
  * Some choices: Space, Aliens, Planet Surface, High flying, Low flying, Insects
- Design and Implement follow mechanics - usage examples:  
  * PlayerDrone is accompanied by another Drone object that follows with predefined logic function  
    - When the player-controlled leader is destroyed, a following Drone takes over  
  * EnemyDrone groups can be made where the leader has a Path to follow and the others follow it  
    - Followers will follow the leader using predefined logic function  
    - When the leader drone is destroyed, it's next follower takes over and continues the Path  

- Create base Upgrade class
- Implement some basic player upgrades and allow player collide / shoot to obtain
- Implement spawning of enemies, obstructions, upgrades
- Create a Path class - will need at least the following
  * Array of Points that represent destinations to move to
  * A next() function that will return the next destination based on logic
    - Create ping-pong logic
    - Create loop-back logic
    - Create random logic
- Integrate game objects with movement patterns and path system to use for steering
- Implement sound
  * Create Sound object
    - name-of-file
    - priority
    - reference to sound from browser
  * Create SoundManager
    - Add Sound objects for the game into a Dictionary (HashMap)
    - Sound files should have unique names to prevent overwriting
    - Sounds can be played by calling the SoundManager.play('name-of-sound')
      * the 'name-of-sound' should not require a file extension
    - Set cap for max number of sounds to be played at one time
      * May require to add Priority values to sounds
      * If a new sound needs to play with max count reached - remove lowest priority
- Create particle system
- Create parallax effects