**Getting Started:**

At the start you need to clone the project. To the project has folder with the name "lib" that include 5 jars that must be added to the path of the software used.

There are two options for running a game, with a graphical window and without a graphical window.
1. If you want to run the game without a graphical window all you have to do is to login to the server (see the example below), create an object from GameManager class with a specific scenario and then call the automaticGame() function from that object.
It is looks like that:
 try{
  Game_Server.login(your id);
  GameManager <name> = new GameManager(scenario number);
  <name>.automaticGame();
  } catch (FileNotFoundException e){
  }
* You need to wrap it in try/catch block because there is an error option because of the save to KML.

2. If you want to run the game with a graphical window you need to create an object from MyGameGui class and run the program.
At this point, an empty graphics window will open allowing you to login to the server with your id from the menu at the top of the window and select a scenario.
Note that the scenario selection depends on the stage of the user.
![](https://github.com/bhori/Ex3/blob/master/images/login.png)
![](https://github.com/bhori/Ex3/blob/master/images/login2.png)
![](https://user-images.githubusercontent.com/57112759/72841804-cfae6180-3c9f-11ea-8856-27a1335bc8e0.png)
After selecting the scenario it will be displayed on the screen and you will have to choose whether to play automatic or manual play and then the game will start according to your choice.![](https://user-images.githubusercontent.com/57112759/72841806-d046f800-3c9f-11ea-9ce1-73ca963f0c51.png)
When the game is over, the final result will be displayed on the screen And you will be able to save the game ending as a KML file. ![](https://user-images.githubusercontent.com/57112759/72841808-d046f800-3c9f-11ea-85c3-fe300034ddc3.png)

**Information for the user:**

You can see your status in the game with the following options: 
1. How many games you have played so far.
2. How many games you played at a specific stage.
3. What is your best result for each stage.
4. What is your class position for each stage.
![](https://github.com/bhori/Ex3/blob/master/images/myResults.png)
![](https://github.com/bhori/Ex3/blob/master/images/login2.png)
![](https://github.com/bhori/Ex3/blob/master/images/myResultsOptions.png)