# web service User Guide 

## Compile and package the web service
Open a console and navigate to the folder where all the modules are: OLGAAsAService/OLGA and you can compile and package the web service from there:
```console
cd /path/to/OLGAAsAService/OLGA
mvn --projects OLGA-Core,OLGA-Ws clean install
```
Grab a coffee, stretch your legs, this will take some time... Or skip the tests :
```console
cd /path/to/OLGAAsAService/OLGA
mvn --projects OLGA-Core,OLGA-Ws clean install -DskipTests
```
## Run the web service
The above commands generate the OLGA web service.jar in the folder target inside the module OLGA-Ws, to run the web service with its default parameter do as follow:
```console
cd OLGA-Ws/target
java -jar ./OLGA-Ws-0.0.4-with-dependencies.jar
```
The web service is now running on port 9090, and is reachable at http://localhost:9090/Ontology/OLGAsaas/1.0.0/1.0.
If you want to run the service on another port, open your file explorer and create an application.properties file in the target folder of Olga-Ws and enter the text "server.port=${port}" with your desired port as ${port} or you can modify it before building the web service in "/OLGA-Ws/src/main/resources/application.properties", run the web service as follow:
```console
java -jar ./OLGA-Ws-0.0.4-with-dependencies.jar application.properties
```
The service is now running on port ${port}.
## General Description
### End points:
OLGA As A Service has three end points:
1. Post request to generate the object oriented model based on an ontology model and the URL ends with "/1.0/generate".

    **Parameters:**
 
        * code -> "java or cs or python".

        * name -> String.

        * library-> "trinity[cs] or rdf4j[java] or rdfalchemy[python].

        * preserve-> Boolean "Optional".

        * version-> String follow the version convention "Optional".

        * partial-> Boolean "Optional".

    **Header:** Content-Type-> application/xml.

    **Body:** OWL formatted ontology as raw data.

    **Response:** Generated project.

2. Get request to collect all of the daily log files and the URL ends with "/1.0/admin/collectlogs".

    **Response:** All of the uncleared log files.

3. Get request to clear all of the daily log files and the URL ends with "/1.0/admin/clearlogs".
    
## Use the web service
To demonstrate how to use OLGA web service, we will overlook two options: with Postman, with Java Code.
Start the web service.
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