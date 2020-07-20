# Installing and running the application:

## Installing the application:
For the Installation, make sure you are using Java11 and that you have some kind of IDE like intelliJ where you can run gradle files.
Download the repository and try it out [yourself](https://github.com/JonathanTurriff/SimpleChatJT).

## Running the application:
The project is using application plugin of gradle to run itself.
Within the gradle tasks, you can find a tab called application where there is a RUN task, that is where you will run the program.

![This image shows the Gradle tab](https://i.gyazo.com/d68fb56220aded0a7d11c31358ff75d2.png)


It is by default set to running the ClientConsole.java file but if you wanted to make it run ServerConsole.java,
you have to change the "mainClassName = 'src.ClientConsole'" in [build.gradle](https://github.com/JonathanTurriff/SimpleChatJT/blob/master/build.gradle) to "mainClassName = 'src.ServerConsole'" and repeat the run action above.

![Like this](https://i.gyazo.com/ab2aed0e11ceefcce4e62692f3ac03de.png)
