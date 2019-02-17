### Mac workflow
1. Open favourite IDE/text editor (Atom, Visual Studio Code, Processing etc) in `/processing/libraries/battlestar/`
2. Now also open a terminal in the same folder `/processing/libraries/battlestar/` (VSC has a terminal in the IDE by default and other IDEs can add this if it gets annoying).
3. If you want to start a new bit of work (on a new branch), as Tim suggests the easiest thing is probably to go to github https://github.com/lao8n/battlestar and create a new branch. You do this by 1. clicking on development branch (we want all branches to come off development not master) 2. typing your new branch name 3. clicking create new branch where in this case my new branch is called test_setup. If you want to continue on an already existing remote branch then ignore this step.
![create_new_branch](https://github.com/lao8n/battlestar/blob/master/images/create_new_branch_from_development.png)
3. Type `git checkout development` in the terminal. This moves you into your local (i.e. on your computer) development branch (it should create this branch locally if it doesn't exist as well)
4. Type `git fetch --all` in the terminal. This step collects all updates from remote repos (basically github), and in particular makes git aware of any new branches that have been created.
5. Then print all the branches, both local and remote, by typing `git branch --all`. You will notice here that all the remote branches (i.e. on github) are in red. The ones at the top are all the local branches. The green branch with the * is the local branch you are currently using (your origin if you will), the other local branches are in white. You should be on development and in general you should only need 3/4 local branches (white and green ones), one for master, one for development and a couple for tasks you specifically are working on. 
![print_all_branches](https://github.com/lao8n/battlestar/blob/master/images/print_all_branches.png)


2. Write java code in `~/Documents/processing/libraries/battlestar/src/main/java/processing/swarm_wars_library/` and the four folder in there for `engine`, `network`, `scene`, `ui`. 
3. Write processing graphics code in `~/Documents/processing/libraries/battlestar/SwarmWars`
4. Open terminal and type `cd ~/Documents/processing/libraries/battlestar/`, then `gradle build`
5. Then type `processing-java --force --sketch=$PWD/SwarmWars/ --run`