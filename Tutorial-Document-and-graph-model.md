# Document and Graph Models

OrientDB supports *Document*, *Graph* and *Key/Value* data models. This combination provides an extended set of features that can be utilized in several different scenarios.

## Key/Value Model
This is the simplest model of the three. Everything in the database can be reached by a key, where the values can be simple and complex types. OrientDB supports Documents and Graph Elements as values allowing a richer model than the classic Key/Value one. Key/Value model provides "buckets" to group key/value pair in different containers. The most classic use cases with Key/Value Model are:
- POST the value as payload of the HTTP call -> `/<bucket>/<key>`
- GET the value as payload from the HTTP call -> `/<bucket>/<key>`
- DELETE the value by Key, by calling the HTTP call -> `/<bucket>/<key>`

The table below illustrates the comparison between the relational model, the Key/Value model and the OrientDB Key/Value model:

| Relational Model | Key/Value Model   | OrientDB Key/Value Model |
|------------------|------------------|-------------------------|
| Table            | Bucket           | [Class](Concepts.md#class) or [Cluster](Clusters.md) |
| Row              | Key/Value pair   | [Document](Concepts#document) |
| Column           | not available    | Document fields or Vertex/Edge properties          |
| Relationship     | not available    | [Link](Concepts.md#relationships)                    |

## Document Model

The data in this model is stored inside documents. A document is a set of key/value pairs (also referred to as fields or properties) where a key allows access to its value. Values can hold primitive data types, embedded documents or arrays of other values. Documents are not typically forced to have a schema which can be a benefit because they remain flexible and easy to modify. Documents are stored in collections enabling developers to group data as they decide. OrientDB uses the concepts of "[classes](Concepts.md#class)" and "[clusters](Clusters.md)" instead of "collections" for grouping documents. This provides several benefits we will discuss in further sections of the documentation. OrientDB's Document model added the concept of "[LINK](Concepts.md#relationships)" as relationship between documents. With OrientDB you can decide if embedding documents or link them. When you fetch the document all the links are automatically resolved by OrientDB. This is the most important difference with any other Document Databases like MongoDB.

The table below illustrates the comparison between the relational model, the document model and the OrientDB document model:

| Relational Model | Document Model   | OrientDB Document Model |
|------------------|------------------|-------------------------|
| Table            | Collection       | [Class](Concepts.md#class) or [Cluster](Clusters.md) |
| Row              | Document         | [Document](Concepts#document) |
| Column           | Key/value pair   | Document fields          |
| Relationship     | not available    | [Link](Concepts.md#relationships)                    |

## Graph Model

A graph represents a network-like structure consisting of Vertices (also known as Nodes) interconnected by Edges (also known as Arcs). OrientDB's graph model is represented by the concept of a property graph, which defines the following:

 - **Vertex** - an entity that can be linked with other Vertices and has the following mandatory properties:
   - unique identifier
   - set of incoming Edges
   - set of outgoing Edges
 - **Edge** - an entity that links two Vertices and has the following mandatory properties:
   - unique identifier
   - link to incoming Vertex (also known as head)
   - link to outgoing Vertex (also known as tail)
   - label that defines the type of connection/relationship between head and tail vertex

In addition to mandatory properties each vertex or edge can also hold a set of custom properties. These properties can be defined by users, which can make vertices and edges appear similar to documents. In the table below, you can find a comparison between the graph model, the relational data model and the OrientDB graph model:

| Relational Model | Graph Model            | OrientDB Graph Model                     |
|------------------|------------------------|------------------------------------------|
| Table            | Vertex and Edge Class  | [Class](Concepts.md#class) that extends "V" (for Vertex) and "E" (for Edges)|
| Row              | Vertex                 | Vertex                                   |
| Columns          | Vertex and Edge properties | Vertex and Edge properties              |
| Relationship     | Edge                   | Edge                                     |

## What is the best model for you use case?

OrientDB supports both Graph and Document models, so you can use OrientDB as replacement for any Document and Graph NoSQL products. However the main reason why users choose OrientDB is its ability to work in such Multi-Model way by mixing both features of two models in one.