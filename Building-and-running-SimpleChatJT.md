# Installing and running the application:
## Running the application:
The project is using application plugin of gradle to run itself.
Within the gradle tasks, you can find a tab called application where there is a RUN task, that is where you will run the program.

![This image shows the Gradle tab](https://i.gyazo.com/d68fb56220aded0a7d11c31358ff75d2.png)


It is by default set to running the ClientConsole.java file but if you wanted to make it run ServerConsole.java,
you have to change the "mainClassName = 'src.ClientConsole'" in build.gradle to "mainClassName = 'src.ServerConsole'" and repeat the run action above.
![Like this](https://i.gyazo.com/ab2aed0e11ceefcce4e62692f3ac03de.png)
