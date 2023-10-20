
# Mapping

![Mapping](https://raw.githubusercontent.com/jpr0x/hello-world/master/img/Mapping/MappingTab.png)

The **Keys** panel is for setting up identifiers of your nodes and relationships. See [Keys](#).

The **Labels (Exclude)** panel is for excluding labels in mapping. See [Labels](#).

The **Entity** panel is for mapping out nodes and relationships between the two databases. See [Entity Mapping](#).

The **Properties** panel shows the properties of the selected node or relationship in the entity panel. See [Properties](#).

The **Compare** button starts the compare process and will open the compare tab.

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

***

## Labels

A **Label** is a name or identifier to a node or a relationship in a Neo4j database.

To exclude specific labels from mapping and comparing database, go to the **Labels (Exlcuded)** panel and type the label name and click **`+`** or press **`Enter`**.

### Excluding Labels from mapping and compare

Go to the **Mapping > Labels (Exlcuded)** panel, type the label you wish to exclude and click **`+`** or press **`Enter`**.

![Exclude Labels](https://raw.githubusercontent.com/jpr0x/hello-world/master/img/Mapping/Labels_Input.png)