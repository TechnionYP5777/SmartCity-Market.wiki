# What is Maven
Maven, a Yiddish word meaning accumulator of knowledge, was originally started as an attempt to simplify the build processes in the Jakarta Turbine project. There were several projects each with their own Ant build files that were all slightly different and JARs were checked into CVS. We wanted a standard way to build the projects, a clear definition of what the project consisted of, an easy way to publish project information and a way to share JARs across several projects.

The result is a tool that can now be used for building and managing any Java-based project. We hope that we have created something that will make the day-to-day work of Java developers easier and generally help with the comprehension of any Java-based project.
# What Maven use for
Maven’s primary goal is to allow a developer to comprehend the complete state of a development effort in the shortest period of time. In order to attain this goal there are several areas of concern that Maven attempts to deal with:

Making the build process easy
Providing a uniform build system
Providing quality project information
Providing guidelines for best practices development
Allowing transparent migration to new features

# Maven project and module in SmartCity-Market 
In SmartCity-Market project there are 4 modules - Cart, Server, Employee, Common and there is the main maven SmartCity project that holds all those modules. The maven project holds modules which are defined by a stand alone logic contributor. In the maven main project ones can configure the dependencies between the modules of his project.
When creating a module project you need to define its parent project. A module project fan be generated to a single artifact (jar). While compiling the hole project the Reactor (The mechanism in Maven that handles multi-module projects) Collects all the available modules to build, sorts the projects into the correct build order,builds the selected projects in order.

## Configure dependencies
You can add dependency for your module by the graphic tool pom.  
![GUI-dependency](https://postimg.org/image/735dswodv/][img]https://s29.postimg.org/735dswodv/Screenshot_from_2016_12_13_08_28_26.png)  
Or you can add it by the pom xml.  
![xml-dependency](https://drive.google.com/open?id=0B4g5jbhEYGZxU0d2TklxcnRzNk0)  
We can add dependecy for all the modules by adding it to the main project.  
![Project-Dependency](https://drive.google.com/open?id=0B4g5jbhEYGZxT0IzcXNzM3BvZk0)   

## Configure maven compiler  
 We can configure the maven compiler and the JDK.  
![maven-compiler](https://drive.google.com/open?id=0B4g5jbhEYGZxSzFKME5DbFdQUjA)  
## Run maven test
We can run the maven test by: right click on the main project pom.xml -> run as -> maven test.  

# References
[Maven Home Page](https://maven.apache.org/)  
[[LD] Maven in Eclipse (m2e) Toturial](https://www.youtube.com/watch?v=yb-VG-s-Ifc&list=PLwAX_Bwbts_c4iHfJBN9JU1tNdmzgo6E_)


