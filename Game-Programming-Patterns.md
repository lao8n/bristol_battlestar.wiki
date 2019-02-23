### 
Warning code examples may be wrong! I wrote them myself based upon C++ code in Nystrom's book.

### Pattern = Command
* Summary = The command pattern makes a method call a thing
* Reference = Nystrom Game Programming Patterns p21
* Example = Making console buttons configurable
* Approach = create a base class that represents a triggerable game command:
```
// Create interface for executing a game command
@FunctionalInterface
interface Command {
   public void execute() = 0;
}
// Write examples of implementing game command
class JumpCommand implements Command {
   @Override
   public void execute() { jump(); }
}
class FireCommand implements Command {
   @Override
   public void execute() { fireGun(); }
}

// Call method
public class ExecuteCommands {
   public void executeCommand(Command command){
      command.execute();
   }
}
```