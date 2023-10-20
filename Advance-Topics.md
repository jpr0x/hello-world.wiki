## Keys

A **Key** is a unique identifier for each node or relationship.

To set default keys on an entity level, go to the **Mapping > Keys** panel and choose either **Nodes** or **Relationships** from the dropdown for which you want to apply the default key.

![Default Keys](https://raw.githubusercontent.com/jpr0x/hello-world/master/img/Mapping/Keys_NodesRelationship.png)

Type the key name and click **`+`** or press **`Enter`**.

![Input Keys](https://raw.githubusercontent.com/jpr0x/hello-world/master/img/Mapping/Keys_Input.png)

### Composite Keys 

**Composite keys** are a collection of keys separated by the following separators: 
* `+`  plus 
* `,`  comma
* `:`  colon
* `;`  semicolon

> Examples:
> * Uid+Title
> * Uid,Name
> * Title:Year
> * Name;Title