###
Warning code examples may be wrong! I wrote them myself based upon C++ code in Nystrom's book.

# Pattern = Command
## Summary
The command pattern makes a method call a generic thing
## Reference 
Nystrom Game Programming Patterns p21
## Examples
* Making console buttons configurable
* Creating streams of actions for multiplayer games
* Undo and redo functionality
## Approach
* Creates a generic command that can be passed around game objects from client to receiver.
* Client --> invoker --> generic command (with specific instance) --> receiver
## Key points
* Command is abstracted from the request/receiver class. I.e. we can write actions independently from who does the action
* Instead commands are like a stream of objects that are passed from invoker to request/receiver class
## Potential relevance to our game
* Rather than inheriting from GameObject class, perhaps use interfaces for types of actions abstracting the actor from the action? This wouldn't be interfaces of game object but interfaces for actual methods.
* Taking user input away from graphics (and processing) and putting it into game logic

## Code example
```
// Command interface
public interface Command {
   public void execute();
}

// Request/receiver class
public class Ship {
   public void jump() {
       // affect ship attribute
   }
   public void fireGun(){
      // affect ship attribute
   }
}

// Concrete classes implementing Command interface
class JumpCommand implements Command {
   private Ship = ship
   
   // Constructor
   public JumpCommand(Ship ship){
      this.ship = ship;
   }

   public void execute() { 
      ship.jump(); 
   }
}
class FireCommand implements Command {
   private Ship ship;
   
   // Constructor
   public FireCommand(Ship ship){
      this.ship = ship;
   }

   public void execute() { 
      ship.fireGun(); 
   }
}

// Invoker class method
public class UseController {
   private Command command;
   
   // constructor
   public void setCommand(Command command){
      this.command = command;
   }
   public void pressButton(){
       command.execute();
   }
}

// Client class
public class InputHandler{
   UseController controller = new UseController();
   Ship ship = new Ship();
   Command ship_jump = new JumpCommand(ship);
   Command ship_fire_gun = new FireCommand(ship);

   // jump ship
   controller.setCommand(ship_jump);
   controller.pressButton();

   // fire gun
   controller.setCommand(ship_fire_gun);
   controller.pressButton();
}

```
# Pattern = Flyweight
## Summary
Use sharing to support large numbers of fine-grained objects efficiently
## Reference 
Nystrom Game Programming Patterns p33
## Examples
* Share mesh, bark and leaves of trees in a forest, but have individual instances of coordinates and colour
## Approach
* Split object into the shared state, and the specific instances. 
## Key points
* Can optimise GPU by using instance rendering - how do this in Java without using OpenGL? Otherwise might not be relevant.
* Flyweight is purely about efficiency, TypeObject is a similar approach but the goal is minimising the number of classes/writing DRY-er code.
## Potential relevance to our game
* Make swarms use this pattern.

# Pattern = Observer
## Summary
Define a one-to-many dependency between objects so that when one object changes state, all its dependents are notified and updated automatically.
## Reference 
Nystrom Game Programming Patterns p43
## Examples
*
## Approach
*
## Key points
*
## Potential relevance to our game
*
## Code example
```
```

# Pattern = Component

## Summary
Problem of related code, across graphics, sound, logic etc where it all gets dumped into a character's class. Instead, have a wrapper class with instances of graphics, sound and logic classes. 
## Reference
Nystrom - Game Programming Patterns p213
## Examples
* You have a class that touches multiple domains which you want to keep decoupled from each other.
* A class is getting massive/hard to work with. 
* You want to define a variety of objects that share different capabilities, but using inheritance doesn't let you pick the parts you want to reuse precisely enough.
## Approach
* Divide up game character class along domain boundaries e.g. I/O, Physics, Graphics, Sound etc.
* Then use plug-and-play objects as components, with a container of components or entity class to tie them all together. 
## Key points
* Potential disadvantage is that with performance-critical inner loops it may be slower because any reference is indirect. Data locality pattern may be able to help mitigate this.
* Update method is called once per game loop.
* Ideally want to hide component behind an interface, to abstract away the implementation.

## Potential relevance to our game
* Good way to separate methods e.g. I/O, physics, graphics etc. from each other.
## Code example
```
// Container class
public class Bjorn {
   private int velocity;
   private int x, y;
   private inputClass = new inputClass();
   private physicsClass = new physicsClass();
   private graphicsClass = new graphicsClass();
 
   public void update(this, World world, Graphics graphics) {
      inputClass.update(this);
      physicsClass.update(this, world);
      graphicsClass.update(this, graphics);
   }
}
```