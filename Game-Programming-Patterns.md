### Pattern = Command
* Summary = The command pattern makes a method call a thing
* Reference = Nystrom Game Programming Patterns p21
* Example = Making console buttons configurable
* Approach = create a base class that represents a triggerable game command:
```
interface Command {
   public void execute() = 0;
}
class JumpCommand implements Command {
   public void execute() { jump(); }
}
class FireCommand implements Command {
  public void execute() { fireGun(); }
}
```