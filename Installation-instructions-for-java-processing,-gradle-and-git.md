### Mac Steps 
1. Download processing from this link https://processing.org/download/
2. Open processing and in the tools menu at the top, press install processing-java https://atom.io/packages/processing
3. Install gradle - open terminal and write `brew install gradle`. If this doesn't work text Nick.
4. Navigate in terminal to `~/processing/libraries` and then type `git clone https://github.com/lao8n/battlestar.git`
5. `cd battlestar`
6. `gradle build`it should do some stuff and then say 'BUILD SUCCESSFUL'
7. Then type `processing-java --force --sketch=$PWD/SwarmWars/ --run`

### Linux Steps
1. Download processing Linux 64-bit from https://processing.org/download/
2. Go to `Downloads` folder and right-click `processing-3.5.3-linux64.tgz` and click `Extract here`.
3. Open a terminal and type `sudo mv ~/Downloads/processing-3.5.3-linux64/processing-3.5.3 /opt/` - this moves the processing-3.5.3 folder into /opt/. Confirm this has worked by `cd /opt/processing-3.5.3` and then `ls` where you should be able to see a file called 'processing-java'. Then type `processing-java` and you should get a print out with some example instructions. 
4. Now create a symbolic link by typing `ln -s /opt/procesing-3.5.3/processing-java /usr/bin/processing-java`. 
5. Test the symbolic link by typing `cd ~/Documents'. Then type `processing-java` in the terminal and see if you get the same print out of example instructions as in step 3.
6. Now we need to download gradle. Open a terminal and type `wget https://services.gradle.org/distributions/gradle-5.2.1-bin.zip -P /tmp`. Then type `sudo unzip -d /opt/gradle /tmp/gradle-*.zip`. Finally verify that the installation worked by typing `ls /opt/gradle/gradle-5.2.1` and you should see some files. 
7. Then we need to set up environment variables. Type `sudo atom /etc/profile.d/gradle.sh`. And copy paste the following anywhere in the file 
`export GRADLE_HOME=/opt/gradle/gradle-5.2.1
 export PATH=${GRADLE_HOME}/bin:${PATH}`
8. Make the file executable by typing `sudo chmod +x /etc/profile.d/gradle.sh`
9. And load the environment variables by typing `source /etc/profile.d/gradle.sh`
10. Check gradle installation worked by typing `gradle --version` and you should see a statement including 'Gradle 5.2.1'
11. Navigate in terminal to `~/sketchbook/libraries` and then type `git clone https://github.com/lao8n/battlestar.git`
12. Find the processing 'sketchbook/libraries' folder (on Linux it is in my home folder for example), then do 
13. `cd battlestar`
14. `gradle build`it should do some stuff and then say 'BUILD SUCCESSFUL'
15. Then type `processing-java --force --sketch=$PWD/SwarmWars/ --run`