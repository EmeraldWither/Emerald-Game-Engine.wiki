To get started, make sure that you have Java 8 installed on your system, and an IDE. This guide will use IntelliJ.

First, verify your java version
```bash
$ java -version
openjdk version "1.8.0_372"
OpenJDK Runtime Environment (Zulu 8.70.0.23-CA-linux64) (build 1.8.0_372-b07)
OpenJDK 64-Bit Server VM (Zulu 8.70.0.23-CA-linux64) (build 25.372-b07, mixed mode)
```

This guide will assume that you are using Azul Zulu as your JDK.

To get started with the code, you can either build the code yourself, or use the prebuilt source jars. 

# Obtaining Code

## Compiling from source

To get started, clone the repo.

> `$ git clone https://github.com/EmeraldWither/Emerald-Game-Engine.git`

> `$ cd Emerald-Game-Engine`

### Maven
This command will publish the library to your local Maven Repo for use with Gradle. 

> Unix: `$ ./gradlew publishToMavenLocal`

> Windows: `$ gradlew publishToMavenLocal`


### Jar File
You can also create a jar file, and then add it manually to your IDE as well.

> Unix: `$ ./gradlew jar`

> Windows: `$ gradlew jar`

There will be 3 jar files created. 
> You can find the API jar file under `PROJECT_HOME/api/build/libs/api-vXX.jar`

> You can find he implementation (engine) jar file under: `PROJECT_HOME/api/build/libs/impl-vXX.jar`

> You can find the full Game Engine (api + impl) jar file under: `PROJECT_HOME/build/libs/Emerald-Game-Engine.jar`


# Project Setup
 
## Gradle