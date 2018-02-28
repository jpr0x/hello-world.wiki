# Create a C# Hello World console application with Blueprint41
This topic contains a step-by-step introduction to building a simple C# .NET console application with Blueprint41. 

## Prerequisites
* Get Blueprint41 on [NuGet](https://www.nuget.org/packages/Blueprint41/).
* Install the [Blueprint41 extension](https://www.nuget.org/packages/Blueprint41/) for Visual Studio project template.

## A simple Hello World application
Begin by creating a simple "Hello World" console application. Follow these steps:

1. Launch Visual Studio 2017. Select **File > New > Project** from the menu bar. In the _New Project*_ dialog, select the **Visual C#** node. Then select the **Blueprint41** project template. In the **Name** text box, type "HelloWorld". Select the **OK** button.

![New Project](https://github.com/j-prox/hello-world/blob/master/01-NewProject.png?raw=true)

2. Visual Studio uses the Blueprint41 template to create your solution. The Blueprint41 template contains projects, the `Datastore` and `Datastore.Generated` and it already has a reference on Blueprint41 NuGet package. 

![Blueprint41 Solution](https://github.com/j-prox/hello-world/blob/master/02-SolutionFiles.png?raw=true)

The `Datastore` project contains a class `MyDatastore` which inherits from `Blueprint41`'s `DatastoreModel` and the `Datastore.Generated` project contains folders (Entities, Nodes, Relationships) and files (Generate.tt and System.CodeDom.dll).