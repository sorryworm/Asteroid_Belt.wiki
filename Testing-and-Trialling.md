Testing Procedures:

1. The player's sprite was initially able to move off the of game screen in game version 1.3. This was fixed in game version 1.3.1 where the player's sprite will be stopped at the game screen's boundary.

![](https://github.com/sorryworm/Asteroid_Belt/blob/Images/Capture3.PNG)

2. When the shooting system was introduced in game version 1.7, you could only shoot once before it would stop permanently. This was fixed before the version was released as a commit by making projectileNumber = 2 instead of 1.

![](https://github.com/sorryworm/Asteroid_Belt/blob/Images/Capture2.PNG)

3. Initially, when you pressed the start button you would type into the name bar when holding w, a, s or d. This was fixed in game version 1.6 by focusing on the name bar at first and then locking it once the player entered their name.

![](https://github.com/sorryworm/Asteroid_Belt/blob/Images/Capture4.PNG)

4. When implementing the lives system in game version 1.4, the player could press start again to continue even if they had lost all their lives. This was also fixed in game version 1.6 by locking the start button after the end message displayed.

![](https://github.com/sorryworm/Asteroid_Belt/blob/Images/Capture.PNG)

5. When the name system was first implemented, you could type in characters other than letters eg. numbers/special characters. This was fixed in game version 1.6 by using regex to check if the characters entered were only letters.

![](https://github.com/sorryworm/Asteroid_Belt/blob/Images/Capture5.PNG)