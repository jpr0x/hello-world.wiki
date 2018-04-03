## Blueprint41 Query

Blueprint41 Query is based on cypher query language. See [Cypher Query Language](https://neo4j.com/developer/cypher-query-language).

Using the database model, we generate classes that you can use to construct cypher queries in a fully type-safe manner. Unlike the magic string equivalent of these queries, their type safe cousins give you full intellisense support. The good thing is that manually written one-off code will generate a compile time error as soon as the database model was refactored in an incompatible manner. This means that generated code and manually added tweaks can be guaranteed to be compatible. 

### Create Compiled Query 

1. On the `HelloWorld` project, select the file `Program.cs`, then create the static method `DisplayGreetingsByPersonName(string)`. In the method, create a transaction and create the compiled query to get the greetings by `PersonName` and pass the returned value to a variable `compiledQuery`. See image below.

![Blueprint41 Query](https://raw.githubusercontent.com/j-prox/hello-world/master/01-Query.png)

