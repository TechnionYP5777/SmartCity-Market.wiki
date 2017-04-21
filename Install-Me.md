In this wiki we'll try give quick & simple instructions for installing and running our software.

First thing you need to do is installing the environment needed for our software, do this by following the instructions in https://github.com/SpartanRefactoring/Spartanizer/issues/736 + maven + Sparatanizer plugin for eclipse.

After doing this we can start being more specific to our project:

1. In your linux os, cd to the location you want the project to be downloaded to and use **git clone https://github.com/TechnionYP5777/SmartCity-Market.git**

2. Install javafx on your machine in the following way:
     - install javafx on linux (apt-get install openjfx)
     - install javafx from tutorial 
       (https://wiki.eclipse.org/Efxclipse/Tutorials#Tutorial:_Adding_e.28fx.29clipse_to_eclipse)
     - download gluon scene builder (http://gluonhq.com/download/scene-builder-linux-deb/)
     - apply scene builder for eclipse via windows->preferneces->javafx-> set scenebuilder path

3. Import the project using eclipse. Use the "Import existing project" in eclipse and navigate to "SmartCity-Market" dir.

4. Basically we are done. What's left to do in order to verify all works OK is to run "mvn clean install" from the command line in the projects dir. The command output should be SUCCESS for each module in our project. (Common, Customer, Employee, Server)

Enjoy ! :)
 
 