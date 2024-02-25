# Project-Setup

Actually no build binaries exist so if you want to deploy the application or just want to code with me (PRs welcome :) ) you need to do some initial
setup.

## Requirements

* Java 21 JDK
* Node.js 18
* Maven
* Docker
* An IDE (like Intellij or Visual Studio Code)
* Openapi-Generator installed globally as a npm package.

## Development Environment

First switch to footystats-tool-backend/docker/mongo directory and execute the script start-mongo-container.sh. This scripty fires up docker-compose
which creates a mongodb and mongo-express container. If this is done the script prepares the mongodb 'converting' it into a replicaset. This is
necessary in order to make Spring Transactions work with the mongodb and it is the only reason why a shell script is needed to create and start the
containers. So if the container exists you can start them via docker-compose start.

Next step is starting backend and frontend. This is fairly simple, create a run configuration for both applications (steps may vary depending on your
IDE) and start these. For the backend application make sure to activate the Spring Profile 'dev'.