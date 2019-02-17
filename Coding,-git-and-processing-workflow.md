### Daily workflow git setup
1. Open favourite IDE/text editor (Atom, Visual Studio Code, Processing etc) in `~/Documents/processing/libraries/battlestar/` on Macs and `~/sketchbook/libraries/battlestar/` on Linux.
2. Now also open a terminal in the same folder i.e. the `battlestar` one (VSC has a terminal in the IDE by default and other IDEs can add this if it gets annoying).
3. Type `git checkout development` in the terminal. This moves you into your local (i.e. on your computer) development branch (it should create this branch locally if it doesn't exist as well)
4. Then print all the branches, both local and remote, by typing `git branch --all`. You will notice here that all the remote branches (i.e. on github) are in red. The ones at the top are all the local branches. The green branch with the * is the local branch you are currently using (your origin if you will), the other local branches are in white. You should be on development and in general you should only need 3/4 local branches (white and green ones), one for master, one for development and a couple for tasks you specifically are working on. There will be many remotes but those are other peoples work. You individually only need to worry about staying up to date with development and Tim/I etc. can make sure master and development are maintained properly.
![print_all_branches](https://github.com/lao8n/battlestar/blob/master/images/print_all_branches.png)
6. Type `git pull origin development`. This is a short-hand for fetching and merging from the development branch on the remote (i.e. github) to the local origin (in this case also called development). It will either do a merge or confirm development is 'Already up-to-date'
7. Now we want to move to the new branch we are working on. To do this is the branch hasn't been created before we write `git checkout -b my_branch` or if it already exists locally `git checkout my_branch`. Here you can replace my_branch with whatever you want to call your branch. You should then get a message saying 'Switched to (new) branch my_branch'. You do not to 'pull' any updates from remote here, as each of us should be working independently on their own little branch.

### Coding workflow
8. If you want to write new java code open a file in `battlestar/src/main/java/processing/swarm_wars_library/` and then one of `engine`, `scene`, `network` or `ui`. In VSC it looks like this, but it should look roughly the same in Atom etc. Obviously, having so many folders feels a bit like overkill, particularly as we don't have much code yet, but this is the standard way of doings and makes it easier for some of the other tools to work. 
![file_tree](https://github.com/lao8n/battlestar/blob/master/images/file_paths.png)
9. If you want to write new processing code (i.e. graphics) open `SwarmWars/SwarmWars.pde` (see above image)
10. Having made some changes to the code, you will now probably want to see what it looks like in processing. To do this open the terminal (and making sure you are in `~/Documents/processing/libraries/battlestar/` for Macs and `~/sketchbook/libraries/battlestar` for type `gradle build`. It should do some stuff and then say 'BUILD SUCCESSFUL'
11. Then type `processing-java --force --sketch=$PWD/SwarmWars/ --run` and a processing screen should pop up. For those who are using VSC this [package](https://github.com/TobiahZ/processing-vscode) and vscode files means you can just type Ctrl-Shift-B instead.![](https://github.com/lao8n/battlestar/blob/master/images/gradle_build_and_processing.png)

### Github updates

