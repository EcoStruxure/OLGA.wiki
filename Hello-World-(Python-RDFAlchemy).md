## Hello World Example in Python (rdfAlchemy)

In this example, we will go through the instantiation of an ontology model (classes and relationships) programmatically. We will rely on a set of annotated classes compatible with the [RDFAlchemy](https://pypi.python.org/pypi/RDFAlchemy/) library to generate a topology instance specific to a site. The generated topology will be serialized in an rdf file or other standard formats (jsonld, n3, etc).

 ## Pre-requisites:

1. OLGA-CLI already compiled: `mvn clean install --projects OLGA-Core,OLGA-CLI -DskipTests=True`
2. Java IDE (eclipse or other)
3. A Java Virtual Machine (version > 1.8) [download JVM 1.8](http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html)
4. [Maven](https://maven.apache.org/install.html) with version > 3.5.0
5. M2_HOME must be set as an environment variable name
6. Protégé is an open source ontology editor provided by Stanford University. [download Protégé](http://protege.stanford.edu/products.php#desktop-protege).
7. [Python](https://www.python.org/downloads/) with (version == 2.7) installed, RDFAlchemy is still not python 3 compliant. 
8. [Pip](https://pip.pypa.io/en/stable/installing/) installed
9. pip install [twine](https://pypi.python.org/pypi/twine)
10. pip install [wheel](https://pip.pypa.io/en/stable/reference/pip_wheel/)
11. pip install --upgrade setuptools [setuptools](https://pypi.python.org/pypi/setuptools)
12. Download [RDFAlchemy.tar.gz](https://pypi.python.org/pypi/RDFAlchemy/) and pip install RDFAlchemy.tar.gz.

    Or download the source code from [RDFAlchemy github](https://github.com/gjhiggins/RDFAlchemy) and install it ```python setup.py install```

[RDFAchemy](https://github.com/gjhiggins/RDFAlchemy) is a Python based serializer, it is an extension for RDFAlchemy. It is very easy to use. It relies on code decoration.

### 1. Generate a Library from the Demo Ontology
First, retrieve the [ExampleDemoOntology.owl](https://github.com/EcoStruxure/OLGA/blob/master/docs/example/ExampleDemoOntology.owl) and generate a library to a given ${Path Of Your Choice} or "." for the current directory:

```console
java -jar OLGA-Cli/target/OLGA-Cli-0.0.4-with-dependencies.jar --code python --library rdfalchemy --name DemoExample --path docs/example/ExampleDemoOntology.owl --out .
```

The following sections will go through the steps need to instantiate an ontology, and serialize it in a file.
The source code for these steps can be found [here](https://github.com/EcoStruxure/OLGA/blob/master/docs/rdfAlchemyExample/Source_demoExample.zip).

### 2. Install the generated library from the Demo Ontology
Install the DemoExample library (.whl) which is available in the generated **dist **folder.
```
pip install ${yourGenerationFolder}\DemoExample-0.0.1a1-py2.py3-none-any.whl
```
![](https://github.com/EcoStruxure/OLGA/blob/master/docs/figures/pythonInstall.JPG)

### 3. Instantiate the Ontology Model
The generated library `demoexample-XXX.whl` contains already the generated interfaces, classes with their annotations. Therefore, the instantiation can take place:
```Python
```