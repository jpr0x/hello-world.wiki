# Refactoring Model
This topic will guide you on how to refactor the Blueprint41 datastore model.

The database meta-model is defined in C# code and represents a stricter version of the neo4j schema. It defines the types of nodes, which properties they have and the relations the node type can have. For the relations, it defines the multiplicity of the relationships. The database meta-model feels more like a class definition than a graph definition, which makes sense when you realize that the data eventually needs to be exposed in a public interface composed of classes. Storing the database meta-model in this way reduces the impedance mismatch between the graph and objects.

## Refactor the "Greeting" entity
To rename the property `PersonName` to `Name` and `GreetingMessage` to `Message`, go to "HelloWorld.Model" project, and select the file "Datastore.cs".

1. Create the `Upgrade1` method and implement the code for renaming the `Greeting` entity properties.

**Important:** Don't forget to set a `Version` attribute for the `Upgrade1` method so that it will be included in the database update.

![Refactor](https://raw.githubusercontent.com/j-prox/hello-world/master/01-Refactor.png)

2. After implementing the code for refactoring the datastore model, next step is to generate the type-safe models based on the updated datastore model. See [generate type-safe models](https://github.com/j-prox/hello-world/wiki/Generating-Type-Safe-Model).

3.  Run the **"HelloWorld"** application. Select **Debug > Start Debugging** or you can press **F5**.

       Oopps! There are errors while compiling the "HelloWorld" project.

![Refactor-Compile Error](https://raw.githubusercontent.com/j-prox/hello-world/master/02-ErrorList.png)

   Since the database meta-model has changed by generating the type-safe models, the `Greeting` entity properties have now changed its name from `PersonName` to `Name` and `GreetMessage` to `Message`. Now, you need to update the codes that use the previous properties.

4.  To fix the codes that still uses the previous properties and previous methods, click each item in the error list and you will go directly to the line of codes that needs to be fixed.

![Refactor-Compile Error](https://raw.githubusercontent.com/j-prox/hello-world/master/02-Refactor-DisplayGreetingsByPersonName-Error.png)

To fix the code, focus the cursor to the code that needs to be fixed and press **Ctrl + Space** to display the available `Greeting` entity members and select the appropriate member to use.

To fix the query in the `DisplayGreetingsByPersonName` method, focus the cursor to the `PersonName` and press **Ctrl + Space** to display the available `Greeting` entity members and select `Name`.

![Fix](https://raw.githubusercontent.com/j-prox/hello-world/master/03-Refactor-DisplayGreetingsByPersonName.png)

For fixing the `GreetMessage` property, replace it with `Message` property.

![Fix](https://raw.githubusercontent.com/j-prox/hello-world/master/03-Refactor-DisplayGreetingsByPersonName.png)