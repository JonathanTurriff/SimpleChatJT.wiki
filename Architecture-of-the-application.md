# Project Architecture

## Patterns or frameworks used:

The main architectural pattern used in this project is the [Client-Server architectural pattern](https://cio-wiki.org/wiki/Client_Server_Architecture). I have a server which passes the information from one client to another.

There were two frameworks used for this project. First one being the [OCSF](http://www.site.uottawa.ca/school/research/lloseng/supportMaterial/ocsf/ocsf.html) framework provided by the [Lloseng](https://github.com/TimLethbridge/Lloseng) repository. The second one being [JavaFX](https://openjfx.io/) which let me create GUIs for my application.

## Important aspects of this repository:

The two main classes that run the whole Client-Server application are [ServerConsole.java](https://github.com/JonathanTurriff/SimpleChatJT/blob/master/src/main/java/src/ServerConsole.java) and [ClientConsole.java](https://github.com/JonathanTurriff/SimpleChatJT/blob/master/src/main/java/src/ClientConsole.java).

[ClientConsole.java](https://github.com/JonathanTurriff/SimpleChatJT/blob/master/src/main/java/src/ClientConsole.java) calls within its main function a file named login.fxml which initiates the GUI. The login.fxml file has a controller named [LoginController.java](https://github.com/JonathanTurriff/SimpleChatJT/blob/master/src/main/java/src/clientGUI/LoginController.java) which controls and sets all the buttons within the [login.fxml](https://github.com/JonathanTurriff/SimpleChatJT/blob/master/src/main/resources/src/clientGUI/login.fxml) GUI. When clicking the button on [login.fxml](https://github.com/JonathanTurriff/SimpleChatJT/blob/master/src/main/resources/src/clientGUI/login.fxml), it activates the handleClick method within [LoginController.java](https://github.com/JonathanTurriff/SimpleChatJT/blob/master/src/main/java/src/clientGUI/LoginController.java) which switches the GUI from [login.fxml](https://github.com/JonathanTurriff/SimpleChatJT/blob/master/src/main/resources/src/clientGUI/login.fxml) to [chatBox.fxml](https://github.com/JonathanTurriff/SimpleChatJT/blob/master/src/main/resources/src/clientGUI/chatBox.fxml). [chatBox.fxml](https://github.com/JonathanTurriff/SimpleChatJT/blob/master/src/main/resources/src/clientGUI/chatBox.fxml) also has a controller named [ChatBoxController.java](https://github.com/JonathanTurriff/SimpleChatJT/blob/master/src/main/java/src/clientGUI/ChatBoxController.java) which handles all the actions from the GUI window. If you press the Enter key, it sends the chat to the server and displays it in the textArea. If you press the logout button, it calls the handleClick method which leads you back to the main screen.

[ChatBoxController.java](https://github.com/JonathanTurriff/SimpleChatJT/blob/master/src/main/java/src/clientGUI/ChatBoxController.java) has an instance variable ChatClient within it that lets the GUI act as the display function for the chat client when it receives or sends information to the server.

[ServerConsole.java](https://github.com/JonathanTurriff/SimpleChatJT/blob/master/src/main/java/src/ServerConsole.java) contains within its main function the file named [start.fxml](https://github.com/JonathanTurriff/SimpleChatJT/blob/master/src/main/resources/src/serverGUI/start.fxml) which initializes the GUI and starts running the application. [start.fxml](https://github.com/JonathanTurriff/SimpleChatJT/blob/master/src/main/resources/src/serverGUI/start.fxml), like all other fxml files has a controller names [StartController.java](https://github.com/JonathanTurriff/SimpleChatJT/blob/master/src/main/java/src/serverGUI/StartController.java) which has methods to handle each component of the GUI but also to switch the application to [console.fxml](https://github.com/JonathanTurriff/SimpleChatJT/blob/master/src/main/resources/src/serverGUI/console.fxml) after the press of a button. [console.fxml](https://github.com/JonathanTurriff/SimpleChatJT/blob/master/src/main/resources/src/serverGUI/console.fxml) also has a controller called [ConsoleController.java](https://github.com/JonathanTurriff/SimpleChatJT/blob/master/src/main/java/src/serverGUI/ConsoleController.java) that handles all interactions between the user and the GUI.

[ConsoleController.java](https://github.com/JonathanTurriff/SimpleChatJT/blob/master/src/main/java/src/serverGUI/ConsoleController.java) has within it an instance variable [EchoServer.java](https://github.com/JonathanTurriff/SimpleChatJT/blob/master/src/main/java/src/server/EchoServer.java) which lets it act as a server while displaying everything from the GUI. Within [EchoServer.java](https://github.com/JonathanTurriff/SimpleChatJT/blob/master/src/main/java/src/server/EchoServer.java), I added a method to indicate if the client is alone or with someone in the SimpleChat client.

Any errors or issues are handled with [AlertBox](https://github.com/JonathanTurriff/SimpleChatJT/blob/master/src/main/java/src/clientGUI/AlertBox.java) which pops up a window and stops the function that had an error.

## State diagram of the Server and Client for the project:

I created a state diagram for a Server and a Client in UMPLE. Here are some of the State diagrams:

Client State machine:

![yes](https://i.gyazo.com/65033f9743c12ad1c7aa25a48f8d54e7.png)

Server State machine:

![yes](https://i.gyazo.com/bd875bcf49a509f45d7c54e379e6942e.png)

## How to improve from my project:
Anything can be done from now to improve my project. The main way would be to improve distribution so that you wouldn't need an IDE or any kind of software to run it.

Another improvement could be done to the server's handleMessageFromClient method and the handleServerCommands method for more possibilities and cool things to be done.

Finally, I think there are millions of ways to improve my project but the best one would be to get people to test it and have other minds to work with os that we can brainstorm to come up with the best version of the program possible.