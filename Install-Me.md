This Wiki is a quick & simple guide for installing and running our software.

# Installation

## Requirements:

1. Operation System: Linux (the project is fully tested on Ubonto 16.04)

Installation: [Click Here](https://www.ubuntu.com/download/desktop)

2. Development environment: Eclipse Neon

Installation: [Click Here](https://www.ubuntu.com/download/desktop)

3. Project Coding language: Java 8.0

Installation: sudo apt-get install default-jdk

4. Maven

Installation: sudo apt-get install maven

5. JavaFX:

Installation:
  a. Install on Linux, On terminal run: sudo apt-get install openjfx
  b. Install on Eclipse, follow tutorial [Here] (https://wiki.eclipse.org/Efxclipse/Tutorials/AddingE(fx)clipse_to_eclipse)

6. Git:

Installation: sudo apt-get install git

## Import project:

1. In your Linux os, go to your eclipse workspace location and clone the project using:

**git clone https://github.com/TechnionYP5777/SmartCity-Market.git**

2. On eclipse, File -> import... -> Maven -> Existing Maven Projects -> choose the directory of 'Smart-Market' which was cloned in step 1.

# Scan application for Android

The SmartMarket supports a scanner to scan the Smartcodes for the employees and customers.

## The application can be downloaded here:

https://drive.google.com/open?id=0B8uDyTacJA40SkNDdG1KSVdWaVk

## Using the scanner

**IP -** The ip to send the barcode to. use ifconfig to find the ip of your machine.

**Port -** Use 4000

Then click on the scan picture and aim for the smartcode.

# Project Execution:

## Running server: 

On eclipse, Run -> Run Configuration -> Java Application:

1. On 'Main' tab: Project -> Browse: Server, Main class: ServerRunner.Main

2. On Arguments tab: -i 127.0.0.1 -n 1 -p 2000  -v ALL -t 50000

* Server usage:

  **-i \<ip\> -** The server IP (Using local ip due to security issues)

  **-n \<number_of_threads\> -** How many threads the server will run on

  **-p \<port\> -** Server port (Currently, the clients configured to communicate on port 2000)

  **-v \<verbosity\> -** Server log verbosity level

  **-t \<time\> -** How long to run the server in minutes

## Running Employee: 

On eclipse, Run -> Run Configuration -> Java Application:

1. On 'Main' tab: Project -> Browse: Employee, Main class: EmployeeGui.EmployeeApplicationScreen

2. On Arguments tab: -i 127.0.0.1 -p 2000 -v true

* Employee usage:

  **-i \<ip\> -** The Employee IP (Using local ip due to security issues)

  **-p \<port\> -** Employee port (Currently, the clients configured to communicate on port 2000)

  **-v \<show opening video\> -** Employee opening video (Currently, configure to show - with true. To disable it configure it false)

    *Note: The 'Employee' application plays video on start, you might get an exception that JavaFx failed to run the video.
       In this case, execture from eclipse the video: Package Explorer -> Employee -> src/main/resources/ -> 
                                                      EmployeeMainScreen -> vid.mp4
       Then you will get a popup to install missing libraries, install all the offered libraries and run the project again.

## Running Customer: 

On eclipse, Run -> Run Configuration -> Java Application:

1. On 'Main' tab: Project -> Browse: Customer, Main class: CustomerGuiScreens.CustomerApplicationScreen

2. On Arguments tab: -i 127.0.0.1 -p 2000 -v true


* Customer usage:

  **-i \<ip\> -** The Employee IP (Using local ip due to security issues)

  **-p \<port\> -** Employee port (Currently, the clients configured to communicate on port 2000)

  **-v \<show opening video\> -** Customer opening video (Currently, configure to show - with true. To disable it configure it false)

*Note: The 'Customer' application plays video on start, you might get an exception that JavaFx failed to run the video.
       In this case, execture from eclipse the video: Package Explorer -> Customer -> src/main/resources/ -> 
                                                      CustomerWelcomeScreen -> vid.mp4
       Then you will get a popup to install missing libraries, install all the offered libraries and run the project again.

For using the project, please read manual.

## Using the app with VMware
If you run the applications in virtual machine, you will need to configure the vm to connect the network adapter directly.
You can find a tutorial for that in [This Wiki](https://github.com/TechnionYP5777/SmartCity-Market/wiki/Configure-VMware-to-enable-virtual-machine-connecting-to-the-Network-Card) 

Good luck & Enjoy ! :)