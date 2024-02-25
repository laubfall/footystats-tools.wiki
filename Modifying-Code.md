# Modifying Code
This page describes everything related to code changes made to footystats-tools-backend and -frontend.

## Changing Rest-API

Changing the Rest Controller means that these changes need to be made inside the frontend code (footystats-tools-frontend) as well. Building the
backend code with maven and profile 'openapi' generated a swagger file that is used by openapi generator that creates or rebuild the frontend code.
The build command is like this (make sure the mongodb is up and running, s. chapter Developement Environment):

```mvn install -DskipTests -P openapi```

If maven executed without errors a swagger openapi file was generated an all the frontend code is generated.