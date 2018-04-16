# Blueprint41 Visual Studio Extension

* The Blueprint41 visual studio extension contains a project template that helps to organized your projects and items in your solution.
* The project template will create **"{ProjectName}.Generated"** and **"{ProjectName}.Model"** projects.
* **"{ProjectName}.Model"** project will contain your datastore model definition (`Datastore.cs`).
* **"{ProjectName}.Generated"** project will contain all the generated type-safe models based on the datastore model definition in the **"{ProjectName}.Model"** project.
	
### Installation

You can download Blueprint41 visual studio extension [here](https://github.com/j-prox/hello-world/blob/master/Blueprint41ProjectTemplate.vsix?raw=true).

***

# Neo4j Plugins
Neo4j plugins contains user defined procedures that are implemented in Java.

Here are the required Neo4j plugins  for Blueprint41:
* **APOC (Awesome Procedures On Cypher)**. See [APOC: An Introduction to User-Defined Procedures and APOC](https://neo4j.com/blog/intro-user-defined-procedures-apoc).
* **Blueprint41 Plugin** - contains Blueprint41 neo4j procedures (e.g [Functional ID](https://github.com/xirqlz/functionalid/blob/master/README.md))

### Installation
* Blueprint41 plugin [here](#).
* Download APOC plugin [here](https://neo4j-contrib.github.io/neo4j-apoc-procedures/#_download_latest_release).