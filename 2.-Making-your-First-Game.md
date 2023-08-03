# Initializing your Game

You can now make a new class which will be your game. Make a new class which extends the "Game" (org.emeraldcraft.engine.api.Game) class. 

```java
public class ExampleGame extends Game {
```

You will have to call the super() constructor of the game class.

```java
public class ExampleGame extends Game {
    public ExampleGame() {
        super("Example Game", 1);
    }
```

The first parameter is the name of the game, with the second being the version.

You will also have to override 2 parent methods as well. 

```java 
public class ExampleGame extends Game {
    public ExampleGame() {
        super("Example Game", 1);
    }

    @Override
    public void init() {

    }

    @Override
    public void onTick() {

    }
}
```

The `init()` method will be called once when you run the Game#start method on the class. It should be used to create any GameObjects, read any data from your filesystem, and run any tasks before the main game loop is started. 

The `tick()` method will be called (by default), every 25ms. This tick method will always be called *after* all of the gameobjects have finished ticking. 

# Creating your First GameObject

We will create a Basic Moving Rectangle which will move across the screen. 

We will first create a `BasicMovingBox` class which extends the GameObject class (org.emeraldcraft.engine.api.gameobjects.GameObject)

```java
public class BasicMovingBox extends GameObject {
```

We will then override the default constructor. 
```java
public class BasicMovingBox extends GameObject {
    public BasicMovingBox() {
        super("Basic Moving Box", new Rectangle(50, 100), 1);
    }
```
> The first parameter to the super() call is the name of the gameobject. 

> The 2nd parameter is the hitbox of the gameobject. We will use the Java rectangle class to specify a width, and a height (50 width, 100 height). 

> The 3rd parameter is the render priority. The higher the number, the higher the layer it will be on. 


We can now override the parent methods. 
```java
public class BasicMovingBox extends GameObject {
    public BasicMovingBox() {
        super("Basic Moving Box", new Rectangle(50, 100), 1);
    }

    @Override
    public boolean shouldRemove() {
        return false;
    }

    @Override
    public void tick() {
        
    }

    @Override
    public void onDraw(Renderer renderer) {
        
    }
}
```

> The `shouldRemove()` method will be called after the class's tick method has been called (but before the ExampleGame.tick). If you wish to remove the gameobject from being ticked and rendered, then returning true will do that. 

> The `tick()` method will be called (by default) every 25ms. All logic should happen here. 

> The `onDraw()` method will be called constantly, and should not contain any kind of game logic. The only logic here should be used only for visuals. 

## Moving the GameObject

The location of the gameObject can be changed by calling the `getLocation()` method, and modifying the x and y fields. 

In this example, we can move the rectangle to the right by increasing the x variable every tick. 
We can also bring the rectangle down by increasing the y value.
```java
    @Override
    public void tick() {
        getLocation().x++;
        getLocation().y = 50;
    }
```

## Drawing to the Screen

We can use the Renderer class to be able to draw things to the screen by using its method in the onDraw method. 
```java
    @Override
    public void onDraw(Renderer renderer) {
        //Draw a red rectangle
        renderer.setColor(Color.RED);
        renderer.drawRectFilled(getLocation().x, getLocation().y, getHitBox().getWidth(), getHitBox().getHeight());
    }
```

The getHitBox() method returns the hitbox of the gameobject, and can be used to draw the rectangle at the right width and height.


## Initializing your GameObject

In the init() method of the ExampleGame class, we can create our gameobject. 
```java
    @Override
    public void init() {
        new BasicMovingBox();
    }
```

The gameobject will be automatically added, and ticked.

# Running your Game
In our main class, we will want to add this code. 
```java
public class Main {
    public static void main(String[] args) {
        GameStarter.start();
        new ExampleGame().startGame();
    }
}
```

The GameStarter will perform certain startup duties required for the game. 

You can now run the program, and will see a rectangle moving across the screen. 

