## Generating a type-safe model

When generating type-safe models, it is necessary to always build the `HelloWorld.Generated` project first before running the custom tool. The codes will be generated based on your `DataStoreModel` (e.g `MyDataStore`) from `HelloWorld.Model` project.

1. On the `HelloWorld.Model`, right-click the file `Generate.tt` and select **Run Custom Tool**. 

![Declare Entity](https://raw.githubusercontent.com/j-prox/hello-world/master/10-RunCustomTool.png)

2. After running the custom tool, on the `HelloWorld.Generated` project, expand the folders to see the generated files.

![Declare Entity](https://raw.githubusercontent.com/j-prox/hello-world/master/11-GeneratedFiles.png)