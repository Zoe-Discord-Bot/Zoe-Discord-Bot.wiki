# Setup a development environment on Windows with Eclipse
## Prerequisites
* Git for Windows : [Link](https://git-scm.com/downloads)
* Java 11 : [Link](https://www.oracle.com/technetwork/java/javase/downloads/jdk11-downloads-5066655.html)
* Eclipse : [Link](https://www.eclipse.org/downloads/)
## Steps
1. Clone the repository : Open in the file explorer the folder where you want to clone the repository. Do a right click on the background and press on _Git Bash here_ ([Example](https://i.imgur.com/cKEeyih.png)). After that, write in the bash the command `git clone https://github.com/KaluNight/Zoe-Discord-Bot.git`(Probably your forked repository in your case) ([Like that](https://i.imgur.com/Kw6KFfE.png)). Press _Enter_ and as you can see, a new folder has been added.
2. Setup the repository in Eclipse : Inside of Eclipse, click on _File > Import Projects From File System_ ([Like that](https://i.imgur.com/UQzXmea.png)). A window will be open, after that press on the _Directory..._ button and select the folder where is the local repository (the file Zoe-Discord-Bot in my example). Press the _Finish_ button after that.
3. Setup the project with Maven in Eclipse : Open the project, right click on the file _pom.xml_, select _Run As > Maven install_ ([Example](https://i.imgur.com/kJy0SwA.png)). The project will be installed locally.
4. Run the project (**Require a Riot api key and a Discord Tocken**) : Right-Click on Zoe.java and press on _Run As > Run Configurations_. Create a new configuration for the project (double click on _Java Application_ section) and go to the _Arguments_ tab. Change the text on the window following [this](https://i.imgur.com/HwjdAek.png) picture. Press Run and enjoy !