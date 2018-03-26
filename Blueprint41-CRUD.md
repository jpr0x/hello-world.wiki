## Blueprint41 CRUD

The following steps will guide you on how to create a new instance of the `Greeting` entity, read, update and delete it.

### Setup database connection and datastore model 
1. Start by including the following namespaces:

![using Namespaces](https://raw.githubusercontent.com/j-prox/hello-world/master/13-UsingNamespaces.png)

2. Setup the database connection, specify the database server and its authentication credentials.

![Setup DB Connection](https://raw.githubusercontent.com/j-prox/hello-world/master/14-SetupDBConnection.png)

3. Create an instance of your datastore model `DataStore` and perform a database upgrade.

![Datastore Upgrade](https://raw.githubusercontent.com/j-prox/hello-world/master/15-DataStoreModel-Upgrade.png)

### Creating `Greeting` record

1. Create the static method `CreateGreetings`. In the method, create a transaction and instantiate new objects for the `Greeting` entity. Then call the `CreateGreetings` method in the `main` method.

![GreetingInstance](https://raw.githubusercontent.com/j-prox/hello-world/master/16-CreateGreetings.png)

_**Important:** Always commit the transaction to persist the objects created._

### Reading all `Greeting` records

1. Create the static method `GetAllGreetings`. In the method, create a transaction and use the method `Greeting.GetAll()` method to get all the `Greeting`s record and display the `greeting.GreetMessage` and `greeting.PersonName`.

![GreetingInstance](https://raw.githubusercontent.com/j-prox/hello-world/master/17-ReadAllGreetings.png)