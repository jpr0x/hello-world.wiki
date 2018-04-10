# Refactoring Model
This topic will guide you on how to refactor the Blueprint41 datastore model.

The database meta model is defined in C# code and represents a stricter version of the neo4j schema. It defines the types of nodes, which properties they have and the relations the node type can have. For the relations, it defines the multiplicity of the relationships. The database meta model feels more like a class definition than a graph definition, which makes sense when you realize that the data eventually needs to be exposed in a public interface composed of classes. Storing the database meta model in this way reduces the impedance mismatch between the graph and objects.

## Refactor the "Greeting" entity
To rename the property `PersonName` and `GreetingMessage`, go to "HelloWorld.Model" project, and select the file "Datastore.cs".

1. Create the `Upgrade1` method, and implement the code for renaming the `Greeting` entity properties.

**Important:** Don't forget to set a `Version` attribute for the `Upgrade` method.

