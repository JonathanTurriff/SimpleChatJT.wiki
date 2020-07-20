# Project Architecture

## Patterns or frameworks used:

The main architectural pattern used in this project is the [Client-Server architectural pattern](https://cio-wiki.org/wiki/Client_Server_Architecture). I have a server which passes the information from one client to another.

There were two frameworks used for this project. First one being the [OCSF](http://www.site.uottawa.ca/school/research/lloseng/supportMaterial/ocsf/ocsf.html) framework provided by the [Lloseng](https://github.com/TimLethbridge/Lloseng) repository. The second one being [JavaFX](https://openjfx.io/) which let me create GUIs for my application.

## Important aspects of this repository:

The two main classes that run the whole Client-Server application are [ServerConsole.java](https://github.com/JonathanTurriff/SimpleChatJT/blob/master/src/main/java/src/ServerConsole.java) and [ClientConsole.java](https://github.com/JonathanTurriff/SimpleChatJT/blob/master/src/main/java/src/ClientConsole.java).


## State diagram of the Server and Client for the project:

I created a state diagram for a Server and a Client in UMPLE. Here are some of the State diagrams:

Client State machine:

![yes](https://i.gyazo.com/65033f9743c12ad1c7aa25a48f8d54e7.png)

Server State machine:

![yes](https://i.gyazo.com/bd875bcf49a509f45d7c54e379e6942e.png)

## How to improve from my project: