# Webservice User Guide 

## Compile and package the Webservice
Open a console and navigate to the folder where all the modules are: OLGAAsAService/OLGA and you can compile and package the webservice from there:
```console
cd /path/to/OLGAAsAService/OLGA
mvn --projects OLGA-Core,OLGA-Ws clean install
```
#### Note: You can modify the port number or the context path in "/OLGA-Ws/src/main/resources/application.properties".
Grab a coffee, stretch your legs, this will take some time... Or skip the tests :
```console
cd /path/to/OLGAAsAService/OLGA
mvn --projects OLGA-Core,OLGA-Ws clean install -DskipTests
```
## Run the webservice
The above commands generate the OLGA Webservice .jar in the folder target inside the module OLGA-Ws, to run the webservice with its default parameter do as follow:
```console
cd OLGA-Ws/target
java -jar ./OLGA-Ws-0.0.4-with-dependencies.jar
```
The webservice is now running on port 9090, and is reachable at http://localhost:9090/Ontology/OLGAsaas/1.0.0/1.0.
If you want to run the service on another port, open your file explorer and create an application.properties file in the target folder of Olga-Ws and enter the text "server.port=${port}" with your desired port as ${port}, run the webservice as follow:
```console
java -jar ./OLGA-Ws-0.0.4-with-dependencies.jar application.properties
```
The service is now running on port ${port}.
## Use the webservice
To demonstrate how to use OLGA Webservice, we will overlook two options: with Postman, with Java Code.
Start the webservice.
### Postman:
If Postman is not installed on your machine download it from [here](https://www.getpostman.com/apps).
Download this [json file](https://github.com/EcoStruxure/OLGA/blob/master/docs/example/OLGA%20As%20A%20Service.Example.json) (called OLGA As A Service.Example.json) with three examples.
Once postman is downloaded and installed and the json file is downloaded, open postman and go to File > Import (or hit ctrl + O) and open OLGA As A Service.Example.json.
You have now imported a collection of three request:
*	Generate simple library: will send a simple ontology to the server for a library to be generated, if you look at the url you will see that the server will generate csharp code (code=cs) relying on the library trinity (library=trinity), feel free to add other options like skip compilation (skipCompile=true), refer to the [user guide](https://github.com/EcoStruxure/OLGA/wiki/User-Guide#options) to see the complete list of options. 
*	Admin collect: will get the logs gathered during the life of the server that is running
*	Admin clear: will get rid of the logs that were gathered before the day that the request is issued

Tip : To download the generated zip file use send and download by clicking on the arrow beside the send button.

### Java Code :
You can find in the [example folder](https://github.com/EcoStruxure/OLGA/tree/master/docs/example) a [zip file](https://github.com/EcoStruxure/OLGA/blob/master/docs/example/WebServiceDemoExample.zip) that contains sample java code to use the webservice. Unzip the file and open the project from your favorite IDE.