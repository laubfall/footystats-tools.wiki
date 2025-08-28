# Setup

Actually no build binaries exist so if you want to deploy the application or just want to code with me (PRs welcome :) ) you need to do some initial
setup.

## Requirements

* Java 21 JDK
* Node.js 18
* Maven
* Docker
* An IDE (like Intellij or Visual Studio Code)
* Openapi-Generator installed globally as a npm package.

## Running a local instance of Footystats-Tools
### Create required Docker Containers
First switch to footystats-tool-backend/docker/mongo directory and execute the script start-mongo-container.sh. This script fires up docker-compose
which creates a mongodb and mongo-express container. If this is done the script prepares the mongodb 'converting' it into a replicaset. This is
necessary in order to make Spring Transactions work with the mongodb and it is the only reason why a shell script is needed to create and start the
containers. So if the container exists you can start them via docker-compose start.

### Start Backend and Frontend
Next step is starting backend and frontend. This is fairly simple, create a run configuration for both applications (steps may vary depending on your. For the backend application make sure to activate the Spring Profile 'dev', intellij users can do this quite simple by choosing a spring boot run configuration and simply add 'dev' to the profile field inside the run-editor dialog.
If you start the application for the first time you have to install all NPM Dependencies for the frontend. Change dir to footystats-tools-frontend and execute this command:

```npm i```

Execution takes a while. If it finished without any errors you are ready to start the frontend. The package.json includes a npm script that does that for you. Some IDE (like Intellij) support clicking on a script inside the package.json in order to start it. If IDE of your choice does not simply create the run configuration (mostly supported by a wide range of IDEs) and chose the script 'start-dev'. As a fallback you can start the frontend via command line:

```
npm run-script start-dev
```

This starts a small server on port 1234 that hosts the frontend application. Now you are ready to go. Open a browser and call localhost:1234, the footystats-tools frontend will show up.

# Modifying Code
Before start making changes to the code base please read the following guidelines and best practices.

## Changing Rest-API

Changing the Rest Controller means that these changes need to be made inside the frontend code (footystats-tools-frontend) as well. Building the
backend code with maven and profile 'openapi' generated a swagger file that is used by openapi generator that creates or rebuild the frontend code.
The build command is like this and start the Spring-Boot-Application (http at port 8082) and an embedded mongo database:

```mvn install -DskipTests -P openapi```

If maven executed without errors a swagger openapi file was generated an all the frontend code is generated.