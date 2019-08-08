Game plan:

![](https://github.com/sorryworm/Asteroid_Belt/blob/20cd4c0f9b6dfad6a5f70d16e3ff2538a72c1ac4/Untitled%20Diagram.png)

Aim: To make a game that allows the player to control a spaceship and dodge/shoot asteroids coming towards them to score points and compare their highscores.

Inputs: Player’s name, menu to start and pause the game, left, right, up and down arrow keys to move spaceship in all directions, spacebar to shoot projectile.

Outputs:  Payer’s name, score, asteroids moving across the screen, spaceship moving in all directions, introduction message and game over message.

Variables: Score(integer, global), lives(integer, global), ammo(integer, global), name(string, global), spaceship(class, local), asteroids(class, local), aliens(class, local), plasma cannon(class, local),

Processing: Program needs to move asteroids across the x axis at varying speeds. Check if there’s a collision between spaceship and asteroids, if there is lose 1 life. Check if asteroids reach left side of panel, if they do move back to right side of the panel. Check if there’s a collision between projectile and asteroid. If a certain score is reached then increase the speed of asteroids and aliens. Check if any arrow keys are pressed (move spaceship) or not pressed (stop spaceship). Check if space is pressed to fire projectile. Enable timers to animate the classes (spaceship, asteroids and projectiles). Check if lives are 0 to stop game.

Indexed Data Structures: An array/list to declare space for a number of asteroids from asteroid class, a list to declare space for the projectile class  

Basic Algorithm of Solution:  
Initialize program;  
Declare variables to be used;  
Display instructions;  
Have player enter a valid player name;  
Enable timers to start the game when user presses ‘start’ button;  
Move asteroids and aliens across the game panel;  
If arrow keys are pressed, move spaceship in corresponding direction;  
If space is pressed move projectile across x axis;  
If a projectile collides with an asteroid;  
  Move asteroid back to right side of the panel;  
If an asteroid collides with spaceship;  
  Lose 1 life;  
  Move asteroid back to right side of the panel;  
If asteroid reaches left side of the panel;  
  Move asteroid back to the right side of the panel;  
  Increase score by 1;  
Continue until ‘stop’ menu button is pressed, lives is 0 or score = 100;  


Classes:  



Asteroid Pseudocode:  
Asteroid() //constructor to set properties and initialize asteroids on form  
X = ..  
Y = ..  
Width = ..  
Height = ..  
Put image in asteroid image.  
Set new rectangle using x, y, width and height.  

drawAsteroid(g)  
Set the position of the asteroids;  
Draw the asteroids on the panel;  

moveAsteroid()  
Set the position of the asteroids;  
If an asteroid reaches the left side of the game panel ;  
 Add 1 to score;  
  Place asteroid back to the right side of the game panel;  
If spaceship intersects with asteroid;  
  Lose 1 life;  
   Move asteroid back to right side of game panel;  





Spaceship pseudocode:  
Spaceship() //constructor to set properties and initialize the spaceship on form;  
X = ..  
Y = ..  
Width = ..  
Height = ..  
Put image in spaceship;  
Set new rectangle using x, y, width and height;  

drawSpaceship(g)  
Set position of spaceship;  
Draw the spaceship on panel;  

moveSpaceship()  
Set position of spaceship;  
If arrow key is pressed;  
  If direction is too close to edge of game panel;  
   Bounce back in the opposite direction;  
  Else move in that direction;  

Projectile pseudocode:  
Missile() //constructor to set properties and initialize projectile on form;  
X = ..  
Y = ..  
Width = ..  
Height = ..  
Put image in missile;  
Set new rectangle using x, y, width and height;  

drawMissile(g)  
Draw missile on form;  
Set position of missile;  
Move missile at a speed of y = ..  

Main form pseudocode:  
Form_Initialize;  
Display instructions;  
Ask for a valid player name;  
  If name contains numbers;  
   Display error message;  
  Else continue;  

mnuStart_Click
If pressed;  
  Set score to 0;  
   Enable timers to animate the classes and start the game;  

mnuStop_Click
If pressed;  
  Stop timers to halt class animations;  

Test Cases:  
Make sure that name can only accept letters and not numbers or special characters  
Make sure that spaceship moves in the correct direction with the corresponding arrow keys  
Make sure that the spaceship doesn’t go out of the panel’s bounds (if it’s too close bounce back)  
Make sure that 1 life is lost if the spaceship collides with an asteroid  
Make sure that projectiles fire when left mouse button is pressed  
Make sure that projectiles properly disappear when intersecting with asteroid  
Make sure that asteroids are placed back at the right side of the panel after reaching the left side  
Make sure that 1 score is added when asteroids are placed back  
Make sure that pause menu button stops timers  
Make sure the if lives are 0 to stop timers and display game over screen  
Make sure that highscores form properly appears  
Make sure that player's name is entered in highscores when they have scored high enough  
Make sure that highscores list saves after closing  

