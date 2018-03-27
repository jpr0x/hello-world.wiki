## Blueprint41 CRUD

The following steps will guide you on how to create a new instance of the `Greeting` entity, read, update and delete it.

### Setup the database connection and the datastore model 
1. On the `HelloWorld` project, select the file `Program.cs`. Then include the following namespaces:

![using Namespaces](https://raw.githubusercontent.com/j-prox/hello-world/master/13-UsingNamespaces.png)

2. Setup the database connection, specify the database server and its authentication credentials.

![Setup DB Connection](https://raw.githubusercontent.com/j-prox/hello-world/master/14-SetupDBConnection.png)

3. Create an instance of your datastore model `DataStore` and perform a database upgrade.

![Datastore Upgrade](https://raw.githubusercontent.com/j-prox/hello-world/master/15-DataStoreModel-Upgrade.png)

### Creating `Greeting` record

1. Create the static method `CreateGreetings`. In the method, create a transaction and instantiate new objects for the `Greeting` entity. Then call the `CreateGreetings` method in the `Main` method.

![GreetingInstance](https://raw.githubusercontent.com/j-prox/hello-world/master/16-CreateGreetings.png)

_**Important:** Always commit the transaction to persist the objects created._

2.  Run the **"HelloWorld"** application. Select **Debug > Start Debugging** or you can press **F5**.

You have successfully created 2 records of the `Greeting` entity.

Note: After creating the 2 records, in the `Main` method, comment the line where the method `CreateGreetings` is called so that it won't create new records.

### Reading all `Greeting` records

1. To display the `Greeting` records with its properties `GreetMessage` and `PersonName`, 
create the static method `GetAllGreetings`. In the method, create a transaction and use the `Greeting.GetAll()`
method to get all `Greeting` records. 

![DisplayGreeting](https://raw.githubusercontent.com/j-prox/hello-world/master/17-ReadAllGreetings.png)

2.  Run the **"HelloWorld"** application. Select **Debug > Start Debugging** or you can press **F5**.

![RunApplication](https://raw.githubusercontent.com/j-prox/hello-world/master/18-DisplayToConsole.png)