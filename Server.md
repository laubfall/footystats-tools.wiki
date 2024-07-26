# Setup a standalone server

## Requirements

* Java 21 JDK
* Node.js 18
* MongoDB Replica Set
* Footystats-Tools Build (Frontend / Backend)
	* application-prod.properties (Customize this file to your needs, based on application.properties)
* OS: Any that is capable of running MongoDB, Java and NodeJS :)


### Windows
This section contains information about running footystats-tools on a windows machine.
#### Run GUI / Backend as Services
Running the GUI and Backend as a Windows Service brings several advantages. For example after a reboot you don't have to care about starting GUI and Backend. Myself running footystats-tools on a mini-windows-pc with services. Here is how to achieve this!

Head down to https://github.com/winsw/winsw and download the winsw.exe File on your windows machine. This tool creates a service for you and we use it to create a service for GUI and one for the Backend. Only things needed are two xml configurations file with the following content:

Backend
`<service>
  <id>footystats-tools-backend</id>
  <name>Footystats-Tools-Backend</name>
  <description>Start the footystats-tools-backend a a service.</description>
  <executable>java</executable>
  <arguments>-Xrs -Xmx1G -jar "C:\Program Files\Footystats-Tools\footystats-tools-backend\target\footystats-tools-backend.jar" --spring.profiles.active=prod</arguments>
  <log mode="roll"></log>
</service>
`

Gui
`<service>
  <id>footystats-tools-frontend</id>
  <name>Footystats-Tools-Frontend</name>
  <description>Start the footystats-tools-frontend as a service.</description>
  <executable>"C:\Users\Daniel\AppData\Roaming\npm\serve.cmd"</executable>
  <arguments>-l 3000 -c ../../footystats-tools-serve-config.json "c:/Program Files/Footystats-Tools/footystats-tools-frontend/dist"</arguments>
  <log mode="roll"></log>
</service>
`

Save these file under a name you want. This name is later the name of the windows service, so name it something like: footystats-tools-backend-service.

Now exec winsw (do this twice, once for Gui and second time for the Backend):
`winsw.exe install your-config.xml`

If the services starts you find the server logs inside the same dir where the configuration files resides.