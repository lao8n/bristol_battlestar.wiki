### Daily workflow git setup*
1. Open favourite IDE/text editor (Atom, Visual Studio Code, Processing etc) in `~/Documents/processing/libraries/battlestar/` on Macs and `~/sketchbook/libraries/battlestar/` on Linux.
2. Now also open a terminal in the same folder i.e. the `battlestar` one (VSC has a terminal in the IDE by default and other IDEs can add this if it gets annoying).
3. Type `git checkout development` in the terminal. This moves you into your local (i.e. on your computer) development branch (it should create this branch locally if it doesn't exist as well)
4. Then print all the branches, both local and remote, by typing `git branch --all`. You will notice here that all the remote branches (i.e. on github) are in red. The ones at the top are all the local branches. The green branch with the * is the local branch you are currently using (your origin if you will), the other local branches are in white. You should be on development and in general you should only need 3/4 local branches (white and green ones), one for master, one for development and a couple for tasks you specifically are working on. There will be many remotes but those are other peoples work. You individually only need to worry about staying up to date with development and Tim/I etc. can make sure master and development are maintained properly. However, on occassion you may wish to type `git fetch --all --prune` just so that your remote repos match what is actually in github.
![](https://github.com/lao8n/battlestar/blob/master/images/print_all_branches.png)

5. Type `git pull origin development`. This is a short-hand for fetching and merging from the development branch on the remote (i.e. github) to the local origin (in this case also called development). It will either do a merge or confirm development is 'Already up-to-date'
6. Now we want to move to the new branch we are working on. To do this is the branch hasn't been created before we write `git checkout -b my_branch` or if it already exists locally `git checkout my_branch`. Here you can replace my_branch with whatever you want to call your branch. You should then get a message saying 'Switched to (new) branch my_branch'. You do not to 'pull' any updates from remote here, as each of us should be working independently on their own little branch.

### Coding workflow
7. If you want to write new java code open a file in `battlestar/src/main/java/swarm_wars_logic/` and then one of `engine`, `scene`, `network` or `ui`. In VSC it looks like this, but it should look roughly the same in Atom etc. Obviously, having so many folders feels a bit like overkill, particularly as we don't have much code yet, but this is the standard way of doings and makes it easier for some of the other tools to work.
 
![file_tree](https://github.com/lao8n/battlestar/blob/master/images/file_paths1.png)

8. If you want to write new processing code (i.e. graphics) open `SwarmWars/SwarmWars.pde` (see above image)
9. Having made some changes to the code, you will now probably want to see what it looks like in processing. To do this open the terminal (and making sure you are in `~/Documents/processing/libraries/battlestar/` for Macs and `~/sketchbook/libraries/battlestar` for type `gradle build`. It should do some stuff and then say 'BUILD SUCCESSFUL'
10. Then type `processing-java --force --sketch=$PWD/SwarmWars/ --run` and a processing screen should pop up. For those who are using VSC this [package](https://github.com/TobiahZ/processing-vscode) and vscode files means you can just type Ctrl-Shift-B instead.![](https://github.com/lao8n/battlestar/blob/master/images/gradle_build_and_processing.png)

11. You may also want to test your files. To do this access the `src/test/java/swarm_wars_logic` folder and replicate the tests that already exist. To run the tests you can either select a specific test (if you are in an IDE like VSC by clicking 'Run test' just above the test code), or by typing `gradle clean test`. The tests will also automatically run everytime you type `gradle build`.
![](https://github.com/lao8n/battlestar/blob/master/images/tests.png)

### Github updates to your remote branch*
12. After writing some code you will probably want to eventually update your remote branch. Think of this as saving your progress on the cloud (i.e. github). First you need to see what changes you have made. Type `git status`. Here you can see it tells me what branch I am on, testing_branch, and that I'm up to date with the remote (i.e. github) version. However, it also says that I have a number of changes not staged for commit (these are listed in red). 
![](https://github.com/lao8n/battlestar/blob/master/images/git_status.png)

13. Next we want to add all files that we have changed (including those we deleted) to be staged for commit. Adding is basically selecting all the files that you want to package together to send to the cloud. You can select these files individually but usually you will want to send all the files so just type `git add --all`. If it works nothing happens.
14. Next type `git commit -m "your message"`. Try to write them in the present tense and make them expressive (>5 words). This step takes the selection of added files and puts them in a package with a message attached to them. It will give you a summary of what happened in your commit.
![](https://github.com/lao8n/battlestar/blob/master/images/new_folders.png)

15. Next type `git push origin my_branch`. Here we are sending the package we made in the commit stage from origin i.e. the local my_branch to the remote my_branch. Git should then ask you for your username and password and then it should print a message including something like my_branch -> my_branch.  ![](https://github.com/lao8n/battlestar/blob/master/images/add_commit_push.png)

### Merge your branch with development*
16. Once you have finished your branch e.g. you added a new script, you will want to merge it with the development branch so everyone else in the team can use it as well. The first step is to locally move to the development branch `git checkout development`
17. Make sure our local development branch is up to date by `git pull origin development`
18. Then do a merge by `git merge --no-ff my_branch` What we are doing here is locally merging the development and your branch. That way if anything goes wrong, the worst case scenario is only your local branches are ruined, and not the shared branches on github. The --no-ff command prevents fast-forwarding so that we can keep the github history of all the changes that were made in case we need to debug.
19. Then we can delete the feature branch that you were using by `git branch -d my_branch`. We can check it is deleted by using `git branch --all` again.
20. Finally, push the changes back to development (where we have already resolved all the merges locally) by `git push origin development`. Note that the development branch does not require any merge requests (i.e. there is no qa) but you still might not be allowed to push if you fail continuous integration tests on travis (right now I haven't written any). Let me know if you cannot push and I will help fix. You should be able to push/pull on your own branches freely, so please make sure you don't actually push/pull to someone else's branch
21. If you want to start a new piece of work just create a new branch starting at step 6!!

\* There are a lot of github terminal steps here, and they can be quite complicated. I recommend using some tools or your IDE to take some of the pain away, but I included the terminal steps as these should work for everyone regardless of your computer or IDE of choice etc. For example, VSC has a really nice git feature, which allows you to do git commands with a few button clicks instead. Tim also some recommendations like visualising the branches etc. that are worth considering.