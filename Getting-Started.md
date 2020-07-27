In order to make a game you must make a class that implements [Game](https://github.com/kakaragame/Engine/blob/master/src/main/java/org/kakara/engine/Game.java).

The start method is called when the game is started. (**Note:** This method cannot contain any graphical calls. GameItems, UIObjects, UIComponents, and anything else that relates to graphics cannot be instantiated in this method.)   
  
The next method is the scene to be loaded when the game starts. [More information about the scene system can be found here.](Scene-System)  
Example:  
```java
@Override
public Scene firstScene(GameHandler handler) throws Exception{
    TitleScreenScene tss = new TitleScreenScene(handler, this);
    return tss;
}
```