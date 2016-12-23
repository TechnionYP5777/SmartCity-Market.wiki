# What is project directory layout?

The project directory layout is the a modules separation for the project.

Each module is an independent application (project). Those modules will be executed separately and independently on different devices.

All the shared code is written in the 'Common' module.

# Modules in SmartMarket project

## Server

This module implements the server application:

1. The server Deals with parallel requests from clients (Cart and Worker/Manager).
2. Store the market database (SQL database).

## Worker\Manager

This module implements the worker\manager application.

## Cart

This module implements the cart (costumer) application.

## Common

This module includes all the shared common classes.

# **High Level Desgin**  
## System Diagram  
![uml](https://s30.postimg.org/rmqgyx9tt/asd.jpg)  

Direct link to the system diagram  
https://s30.postimg.org/rmqgyx9tt/asd.jpg


## Maven Project 
We are using maven to compile our modules.  
There are 4 modules:  
Cart, Employee, Server and Common.  
The main maven project is SmartCity-Market.  
