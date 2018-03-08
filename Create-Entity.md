## Creating Entity

In this topic, you'll create an entity and generate codes using Visual Studio custom tool.

Start by creating the `Greeting` entity in the `HelloWorld.Model` project.

1. On the `HelloWorld.Model` project, select the file `MyDatastore.cs`. Declare a property for the `Greeting` entity.

      public Entity Greeting { get; private set; }

![Declare Entity](https://raw.githubusercontent.com/j-prox/hello-world/master/08-GreetingEntity-Property.png)

2. Defining the `Greeting` entity. In the `Initial` method, add new properties `GreetMessage`, `PersonName` and `Uid` of type `string` and set `Uid` as key.

      Greeting = Entities.New("Greeting")
             .AddProperty("GreetMessage", typeof(string), false)
             .AddProperty("PersonName", typeof(string), false)
             .AddProperty("Uid", typeof(string), false, IndexType.Unique)
               .SetKey("Uid", true);

![Declare Entity](https://raw.githubusercontent.com/j-prox/hello-world/master/09-GreetingEntity-Definition.png)

## Code Generation

On code generation, codes will be generated based on your `DataStoreModel` (e.g `MyDataStore`) from `HelloWorld.Model` project.

3. On the `HelloWorld.Model`, right-click the file `Generate.tt` and select **Run Custom Tool**. After generating the codes, expand the folders on the `HelloWorld.Generated` project to see the generated files.

![Declare Entity](https://raw.githubusercontent.com/j-prox/hello-world/master/09-GreetingEntity-Definition.png)
