# Blueprint41
An Object Graph Mapper for CSharp and Neo4j. 

It has support for defining the object model as a schema. 
It supports refactor scripts written in CSharp, which you can add to your project. 
When you run your program with an older version of the graph, the upgrade script will automatically be executed against the graph. 
It also supports generation of type-safe data objects, so you know at compile time if your code is compatible with the latest upgrades.

### Getting the Library
Blueprint41 ships as a NuGet package.	
	
To install it, run `Install-Package Blueprint41 -Version 1.0.7` in the NuGet Package Manager Console.
Whenever there's a new code pushed to the central source repository, the NugGet package is automatically updated.

[Get started](https://github.com/j-prox/hello-world/wiki/Getting-Started) with Blueprint41.