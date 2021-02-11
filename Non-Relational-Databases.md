* Non-relational databases use a storage model that is optimized for the type of data being stored

* Data may be organized as JSON documents, key-value pairs, or a graph with edges and vertices

* Non-relational databases are better for handling unstructured diverse data


### Document Database

* Document stores are designed to store JSON-like data

* Each piece of structured data is a document, whose format can change over time

{
  "_type": "_doc",
  "_id": "slfiei123345iakl__fj",
  "_version": 1,
}

MongoDB or Elastic Stack

### Key-Value Database

* Amazon's DynamoDB is a key-value store

* Each piece of data is stored as a key-value pair, where the value can have many attributes

* You cannot query the data by anything other than the key

* Many key-value stores allow you to define more than one key

### Columnar Database

* Database is organized by columns rather than rows

Row-based: 1, Susie Walker, 71693, 2, Madi Page, 98221

Column-based: 1, 2 Susie Walker, Madi Page, 71693, 98221

* Each row can have a different set of columns

* Cassandra is a cross between a key-value and columnar database

### Graph Databases

* Data is modeled as a collection of nodes and edges

* The nodes represent data, and the edges represent a relationship between the pieces of data

* Graph databases are ideal for modeling small individual pieces of data with deeply interconnected and complex relationships

* Neo4j is a graph database often used with Python


### NoSQL Databases

* NoSQL refers to not only SQL

* NoSQL databases are non-relational databases

* SQL queries can be used, by often there are other ways to query your data with programming languages and other constructs