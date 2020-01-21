There are two options for running a game, with a graphical window and without a graphical window.
1. If you want to run the game without a graphical window all you have to do is to create an object from GameManager class with a specific scenario and then call the automaticGame() function from that object.
It is looks like that:
 try{
  GameManager <name> = new GameManager(scenario number);
  <name>.automaticGame();
  } catch (FileNotFoundException e){
  }
* You need to wrap it in try/catch block because there is an error option because of the save to KML.

2. If you want to run the game with a graphical window you need to create an object from MyGameGui class and run the program.
At this point, an empty graphics window will open allowing you to select a scenario from the menu at the bottom of the window.
After selecting the scenario it will be displayed on the screen and you will have to choose whether to play automatic or manual play and then the game will start according to your choice.
When the game is over, the final result will be displayed on the screen And you will be able to save the game ending as a KML file. 