### Mac Installation Steps 
1. Download processing from this link https://processing.org/download/
2. Open processing and in the tools menu at the top, press install processing-java https://atom.io/packages/processing
3. Install gradle - open terminal and write `brew install gradle`. If this doesn't work text Nick.
4. Navigate in terminal to `~/Documents/processing/libraries` and then type `git clone https://github.com/lao8n/battlestar.git`
5. `cd battlestar`
6. `gradle build`it should do some stuff and then say 'BUILD SUCCESSFUL'
7. Then type `processing-java --force --sketch=$PWD/SwarmWars/ --run`

### Linux steps
1. Install processing - make sure that processing-jar is accessible in the command line e.g. symlink etc. https://github.com/processing/processing/wiki/Command-Line & https://processing.org/download/. 
2. Install gradle (3.5.3 is fine)
3. Navigate in terminal to `~/sketchbook/libraries` and then type `git clone https://github.com/lao8n/battlestar.git`
3. Find the processing 'sketchbook/libraries' folder (on Linux it is in my home folder for example), then do 
5. `cd battlestar`
6. `gradle build`it should do some stuff and then say 'BUILD SUCCESSFUL'
7. Then type `processing-java --force --sketch=$PWD/SwarmWars/ --run`

### Windows Installation Steps
Pending