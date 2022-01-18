# Intoduction
* MongoDB is document-based NoSql database.
* MongoDB is based on JavaScript and internally uses Mozilla's Spider Monkey JavaScript Engine to execute queries.

## Relational Database vs NoSql Database
**Relational Database**
* The data will be stored in tables that have fixed schema.
* These tables will have relationships like one-to-one, one-to-many, many-to-one, etc.
* To retrieve data we have to write join queries that will collect data from different tables.
* Examples: Oracle, MySql, etc.

**NoSql Database**
* This database internally contains collections, just like the table in relational db.
* Each collection internally contains documents, like records/rows in relational db.
* Data will be stored in separate documents and each document is independent of others.
* Examples: MongoDB

## MongoDB Structure
MongoDB physical database contains several logical databases.
Each database contains several collections.
Each collection contains several documents.

Eg;
* Database: Shopping cart database
* Collections: Customers, Products, Orders, etc
* Customer collection: contains several customer documents
* Data stored in MongoDB as JSON format. [**J**ava **S**cript **O**bject **N**otation]

> document-1:
> {
>  "Name":"John",
>  "Age":"40",
>  "Salary":"10000"
> }

> document-2:
> {
>  "Name":"Robert"
> }

**Note:** No schema restriction

## Key Characteristics of MongoDB
* All information related to a document will be stored in a single place. Therefore to retrieve data, it's not required to perform join operation. Hence retrieval is very fast.
* Documents are independent of each other and have no schema restriction. Therefore we can store unstructured data like video or audio file
* We can perform operations like editing an existing document, deleting a document, and inserting a new document very easily.
* Retrieval data will be in the form of JSON which can be understood by any programming language without any conversion.
* We can store a very huge amount of data hence scalability is more.

**Note:** Performance and Flexibility are the biggest assets of MongoDB.