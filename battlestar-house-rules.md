### Java best practice
* All fields should be private, use public accessor/setter methods if necessary.
* All java methods should have tests. Write tests in `src/test/java/swarm_wars_logic/engine` etc
* Game logic should be entirely in `src/test/java/swarm_wars_logic`, and graphics entirely in `SwarmWars/SwarmWars.pde` (latter may change). Thus a class may have its core logic in java code, with additional graphical methods in processing.

### Git best practice
* Each new task should be written on a new local branch, pushing to git regularly.
* When you complete a task, including tests, push to development remote.