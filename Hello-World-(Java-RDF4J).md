## Hello World Example in Java (rdf4j)

In this example, we will go through the instantiation of an ontology model (classes and relationships) programmatically. We will rely on a set of annotated classes compatible with the [rdf4j](http://rdf4j.org/) library to generate a topology instance specific to a site. The generated topology will be serialized in an rdf file or other standard formats (jsonld, n3, etc).

 ## Pre-requisites:

1. OLGA-CLI already compiled: `mvn clean install --projects OLGA-Core,OLGA-CLI -DskipTests=True`
2. Java IDE (eclipse or other)
3. A Java Virtual Machine (version > 1.8) [download JVM 1.8](http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html)
4. [Maven](https://maven.apache.org/install.html) with version > 3.5.0
5. M2_HOME must be set as an environment variable name
6. Protégé is an open source ontology editor provided by Stanford University. [download Protégé](http://protege.stanford.edu/products.php#desktop-protege).

### 1. Generate a Library from the Demo Ontology
First, retrieve the [ExampleDemoOntology.owl](https://github.com/EcoStruxure/OLGA/blob/master/docs/example/ExampleDemoOntology.owl) and generate a library to a given ${Path Of Your Choice} or "." for the current directory:

```console
java -jar OLGA-Cli/target/OLGA-Cli-0.0.4-with-dependencies.jar --code java --library rdf4j --name DemoExample --path docs/example/ExampleDemoOntology.owl --out .
```

**In case of errors, please check the file path format (\ or /) depending on your operating system: Windows, MacOS, Linux.**

The following sections will go through the steps need to instantiate an ontology, and serialize it in a file.
The source code for these steps can be found [here](https://github.com/EcoStruxure/OLGA/blob/master/docs/rdf4jExample/Source_demoExample.zip).

In case you want to try another ontology make you sure you take a look at the URI Normalization at the user guide section.

### 2. Install The Generated library 
This step allows installing the generated jar in your local repository (.m2) for use in your builds.

Please make sure to execute the following command at the generated code folder. Make sure to update ${YourVersion} in the command line below.
```console
mvn install:install-file -Dfile=target\demoexample-RDF4J-YourVersion.jar -DpomFile=pom.xml
```

### 3. Create a Maven project in your Java IDE
1. Create an empty Maven project in your Java IDE
2. One created, open the pom.xml and add the dependency of the demoExample as follows:
```xml
<dependencies>
 <dependency>
  <groupId>OLGA-RDF4J</groupId>
  <artifactId>demoexample-RDF4J</artifactId>
  <version>0.0.4</version>
 </dependency>
</dependencies>
```

Once added, run `mvn clean`, your project will add the dependency 
![](https://github.com/EcoStruxure/OLGA/blob/master/docs/figures/RDF4J-dependency.JPG)

### 4. Instantiate the Ontology Model
The generated library `demoexample-RDF4J-XXX.jar` contains already the generated interfaces, classes with their annotations. Therefore, the instantiation can take place:

```java
public static void createTopology()
{
 String ns = "http://www.example.com#";
 //Create a floor 1
 IFloor floor1 = new Floor(ns, "f1");
 floor1.setName("floor 1");

 //Create a floor 2
 Floor floor2 = new Floor(ns, "f2");
 floor2.setName("floor 2");

 //Create a Building 1
 Building building1 = new Building(ns, "b1");
 building1.setDescription("North face Building");
 building1.setName("b1");
 building1.addFloors(floor1); //add floor 1
 building1.addFloors(floor2);

 //Create a Temperature measurement
 ITemperature temp1 = new Temperature(ns, "t1");
 temp1.setDescription("this is indoor temperature");
 ITemperatureUnit celsius = new TemperatureUnit(ns, "Celsius");
 temp1.addUnitOfMeasure(celsius);
 temp1.setName("temp1");
 temp1.setTimeStamp((new Date()));
 temp1.setValue(32);

 //Create a Temperature Sensor
 ISensor temperatureSensor = new Sensor(ns, "s1");
 temperatureSensor.setDescription("This is sensor s1");
 temperatureSensor.setName("TempSensor1");
 temperatureSensor.addMeasures(temp1);
 temperatureSensor.addPhysicalLocation(floor1);

 //Create a Humidity measurement
 IHumidity humidity1 = new Humidity(ns, "h1");
 humidity1.setDescription("this is indoor humidity");
 IUnitOfMeasure relativeHumidity = new HumidityUnit(ns, "relativeHumidity");
 humidity1.addUnitOfMeasure(relativeHumidity);
 humidity1.setName("h1");
 humidity1.setTimeStamp((new Date()));
 humidity1.setValue(64);

 //Create a Humidity Sensor
 ISensor humiditySensor = new Sensor(ns, "hum1");
 humiditySensor.setDescription("This is humidity sensor 1");
 humiditySensor.setName("hum1");
 humiditySensor.addMeasures(humidity1);
 humiditySensor.addPhysicalLocation(floor2);
}
```

### 5. Serialize
The output of the topology (ontology instances) can be serialized and saved in a jsonld file. The following, code snippet, serializes the content in an rdf file which can be found [here](https://github.com/EcoStruxure/OLGA/blob/master/docs/rdf4jExample/demoExample.ttl).

```java
public static void serialize()
{
 Rio.write(GLOBAL.model, System.out, RDFFormat.TURTLE);
}
```

### 6. Get some objects

In the C# code generation example [LINQ Queries](https://github.com/EcoStruxure/OLGA/wiki/Hello-World#5-linq-queries), some high level queries based on LINQ were used to retrieve instantiated objects.
However, the RDF4J library is low level oriented where statements and triples are used. Therefore, OLGA generates high level methods to retrieve objects such as:
```java
public static void printAllFloors()
{
 Set<IFloor> floors = Floor.getAllFloorsObjectsCreated();
 for(IFloor floor : floors)
 {
  System.out.println(floor.getName());
 }
}
```