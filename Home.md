Welcome to the Programmeerproject wiki!

## Design Document Hasami Shogi

### Paragraph summary
Hashami Shogi is a Japanese chess game. The dimensions of the board are 9 by 9. Each player has 9 “stones” that can be moved horizontally or vertically. The amount of steps does not matter. The goal is to conquer five stones of the opponent. Stones can be conquered by sandwiching the opponents stones. This means that the opponents stone(s) must be in between your stones. 

For this app the player could play against another person with the help of a Bluetooth connection or against a CPU. The CPU can be easy, this CPU makes random moves. The CPU can also be difficult, this CPU thinks one step ahead before making a move. The end user will have an android application of the Hashami Shogi game. There will be a start screen in which the user can choose to play against another person or against a CPU (easy or difficult). After choosing the game will be started and the user can play the scores will be displayed and after a game is won or lost the user can play again or quit the game. 

A potential problem may be with the CPU, it will be a challenge to create an unbeatable CPU with artificial intelligence. Also the Bluetooth connection may cause problems, because of the constraints, for example, when it is the opponent’s turn, the user cannot move the opponent’s stones, therefore I have to think carefully how I must program this application. Full research must solve these problems. 

The app could be divided in activities, thus the screens that the user will see, and the controls, thus how the game is played (what validate moves are, when a stone is conquered). Furthermore there are two “versions”, namely the CPU as opponent and another person as opponent. The overall app should include these two features as a whole. 

The application should be programmed efficiently in order for the application to work fast. An API for Bitmaps will be needed, since the stones and board need to be created. Also a Bluetooth API will be needed to realize the two player function.

### Preliminary sketch of what the application will look like
![alt text](https://github.com/Rukshar/Programmeerproject/blob/master/doc/preliminary_sketch.png "Preliminary sketch")
 
## List of Classes

### MenuActivity
This is the launch activity. In this activity the user can enter his/her name and can choose to play against a CPU or another person. The CPU is optional and the two-player function belongs to the minimum viable product.

```java
public void cpu{
   //starts gameactivity with cpu as opponent
}

public void twoplayer{
   //starts gameactivity with bluetooth connection 
   //with another player as opponent
}
```

### GameActivity
This is the activity where the game is played. In this activity the board and the stones are displayed. The user can move a stone to another place on the board according to the constraints. Also the names of the two players are displayed and will light up if it is the player's turn. The number of conquered stones will also be displayed.

### WinActivity
The first player that conqueres five stones of the opponent will be the winner. If this is the case the winActivity will be started. The winner's name will be displayed and the option to do a rematch or go back to the menu will appear.

```java
public void menu{
    //takes user back to menu
}

public void rematch{
    //takes user back to game
}
``` 

### Board
This is a Java Class that stores all the information of the board. For example, how many stones there are left on the board, the positions of the stones on the board and all the constraints of the game are also specified in this class. Some functions in this class are:

```java
public void numberOfStones{
    //returns the number of stones
}

public void moveStone{
    //moves the stones from one position to another if 
    //it satisfies the constraints
}
```

## Advanced Sketches
![alt text](https://github.com/Rukshar/Programmeerproject/blob/master/doc/MenuActivity.png "MenuActivity")

This is the MenuActivity, after choosing CPU or two Player the GameActivity will be started.

![alt text](https://github.com/Rukshar/Programmeerproject/blob/master/doc/GameActivity.png "GameActivity")

This is the GameActivity, after winning, the WinActivity will be started

![alt text](https://github.com/Rukshar/Programmeerproject/blob/master/doc/WinActivity.png "WinActivity")

This is the WinActivity, after winning the player can choose to do a rematch or go back to the menu.

## List of APIs
Bitmap API and Bluetooth API
