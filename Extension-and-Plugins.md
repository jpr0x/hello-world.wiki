## Extension - What it does?

* The Blueprint41 visual studio extension contains a project template that helps to organized your projects and items in your solution.
* The project template will create **"{ProjectName}.Generated"** and **"{ProjectName}.Model"** projects.
* **"{ProjectName}.Model"** project will contain your datastore model definition (`Datastore.cs`).
* **"{ProjectName}.Generated"** project will contain all the generated type-safe models based on the datastore model definition in the **"{ProjectName}.Model"** project.
	
## Extension - How to install?

You can download Blueprint41 extension [here](https://github.com/j-prox/hello-world/blob/master/Blueprint41ProjectTemplate.vsix?raw=true).

# Plugins - What it does?
> Neo4j 3.0 introduced the concept of user defined procedures. Those are custom implementations of certain functionality, that can’t be (easily) expressed in Cypher itself. Those procedures are implemented in Java and can be easily deployed into your Neo4j instance, and then be called from Cypher directly. See https://neo4j-contrib.github.io/neo4j-apoc-procedures/index33.html

Here are the required Neo4j plugins in order to run the Blueprint41 without errors:
* **APOC (Awesome Procedures On Cypher)**. See [APOC: An Introduction to User-Defined Procedures and APOC](https://neo4j.com/blog/intro-user-defined-procedures-apoc).
* **Blueprint41 Plugin** - contains Blueprint41 neo4j procedures (e.g [Functional ID](https://github.com/xirqlz/functionalid/blob/master/README.md))

# Plugins - How to install?
* Download Blueprint41 plugin [here](#).
* Download APOC plugin [here](https://neo4j-contrib.github.io/neo4j-apoc-procedures/#_download_latest_release).