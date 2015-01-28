## Hasami Shogi

### Paragraph summary
Hashami Shogi is a Japanese chess game. The dimensions of the board are 9 by 9. Each player has 9 “stones” that can be moved horizontally or vertically. The amount of steps does not matter. The goal is to conquer five stones of the opponent. Stones can be conquered by sandwiching the opponents stones. This means that the opponents stone(s) must be in between your stones. 

For this app the player could play against another person or against a CPU. The CPU can be easy, this CPU makes random moves. The CPU can also be difficult, this CPU thinks one step ahead before making a move. The end user will have an android application of the Hashami Shogi game. There will be a start screen in which the user can choose to play against another person or against a CPU (easy or difficult). After choosing the game will be started and the user can play the scores will be displayed and after a game is won or lost the user can play again or go to the menu. 

A potential problem may be with the CPU, it will be a challenge to create an unbeatable CPU with artificial intelligence.

The app could be divided in activities, thus the screens that the user will see, and the controls, thus how the game is played (what validate moves are, when a stone is conquered). Furthermore there are two “versions”, namely the CPU as opponent and another person as opponent. The overall app should include these two features as a whole. 

The application should be programmed efficiently in order for the application to work fast. An API for Bitmaps will be needed, since the stones and board need to be created.

### Preliminary sketch of what the application will look like
![alt text](https://github.com/Rukshar/Programmeerproject/blob/master/doc/preliminary_sketch.png "Preliminary sketch")
 
## The final list of classes

### MainActivity
This is the launch activity. Can choose to play against a CPU or another person. Also the settings of the CPU can be found in this class, there are two CPU levels, easy and hard. 

### GameActivity
This activity sets the view to a gameView depending on which option was selected in the menu (CPU or two-player). 

### SettingsActivity
This activity contains radiobuttons which can be checked to choose a cpu level.  

### WinGameActivity
This activity is started when a player or cpu has won the game. In this activity the user can choose to play again or go to the menu.

### Board
This is a Java class that stores all the information of the board. For example, how many stones there are left on the board, the positions of the stones on the board and all the constraints of the game are also specified in this class.

### Stone
This is a Java class that stores all the information about one stone, for example, the position of the stone, the color of the stone, if the stone is selected etc.

### GameView
This is a Java class that uses canvas to draw everything that is needed for a two-player view. Examples are the board, stones, colors, statistics, etc.

### CpuGameView
This class is the same as the GameView class, however, some functions are modified to integrate the cpu. 

### AI
This class implements the minimax algorithm for two player games. This was by far the hardest class to implement, because of the numereous boards that had to be copied and stored for the CPU, to choose the best heuristic value. In the end two levels where created, one easy (with almost random moves) and one hard (which takes also the opponents moves in calculation). Another problem that arose was that the game was slow. I had to implement a thread in the CpuGameView to solve this problem. 

## The overall process

The original idea of the app was to create a Hasami shogi app with a Bluetooth two player function and a CPU. It was also an aim to save highscores and to insert the player's name. The minimum viable product should have been the two player Bluetooth function. However, I learned that it was very difficult to write a protocol to transfer data from one phone to the other. I lost a lot of time finding this out. Eventually I decided to change the minimum viable product to playing against a CPU. The difficulties encountered with building the cpu are already explained in the list of classes, however, I would like to point out that the CPU level hard was meant to be unbeatable, however it is not. This, would have been the case if the minimax algorithm could look at least 3 steps ahead (its own move, the opponents move and its own move again). When implementing this, the CPU would be very slow due to the number of copied boards. I did not know how to fix this immediately, therefore the hard cpu can be defeated, however is making intelligent moves. Due to loosing a lot of time figuring out the Bluetooth function and building the cpu, I did not manage to create highscores setting and to let the player fill out its name.