# Getting Started with Graph Modeller

[Download](#) and install the Graph Modeller tool and start modelling.

Before we begin, there are some terms that we need to know. 

## What is Model?

A model represents the future desired database model.

The Graph Modeller helps you maintain the models explicitly in a metadata format.

There are two types of models (main and sub-models).
* The main model contains all the entities and relationships.
* The sub-models allows you to add the specific entities and relationships to limit the display.

On Blueprint41, nodes are represented as entities. 

### Types of Entity
* **Normal Entity** - it is the basic entity and it can't be used as a base entity
* **Abstract Entity** - it can be used as a base entity
* **Virtual Entity** - it can be used as a base entity but it can't be stored in the graph database
* **StaticData Entity** - it can't be used as a base entity but it can contain static data

You can get started using the Graph Modeller tool by following these step-by-step tutorials.

## Defining Your First Model

1. Open the **Blueprint41 Graph Modeller** tool and select **File > New** from the menu bar or you can click the **New** button.

![New Model](https://raw.githubusercontent.com/j-prox/hello-world/master/01-GraphModeller.png)

2. Select a destination to save your model as an XML file.

![Save Model](https://raw.githubusercontent.com/j-prox/hello-world/master/02-GraphModeller.png)

## Creating Entities
