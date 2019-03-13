# Choice of Technologies

The choice of the project's technologies plays an important part on the speed and ease of development, and as such these are the reasons some were chosen in detriment of others.

## Table of Contents
* [Client Application](#client-application)
* [Service](#service)
  * [Database Management System (DBMS)](#database-management-system)
  * [Server and API](#server-and-api)
* [References](#references)

## Client Application

Options:
* Java
* Kotlin
* Android target and compile version

## Service

### Database Management System

When choosing the Database Management System there are a few options to consider, but the first decision is to choose whether to use a relational
database or a document based one.

#### Relational Databases   
##### Advantages:  
* Well defined schema containing table definition and their relationships. 
* Less redundancy due to data normalization.
* To add a new field the table must be updated as well as its relationships if necessary.
* Vertical scalability.
* Consistency and Availability.
* Mature software, the main relational database management systems are well documented and have a large working community.

##### Disadvantages:
* Hard to change structure during production. A single change will have a ripple effect across (potentially) the whole database.
* Inefficient when a huge volume of data is used.

#### Document based    
##### Advantages:
* Dynamic schema, documents can be changed (e.g. when a field is added to a document) with no impact on the rest of the database.
* Documents can be created without having to first define their structure.
* Each document can have its own unique structure.
* Horizontal scalability, good for large or ever-changing data sets.
* Flexible and fast in simple queries.

##### Disadvantages:
* Hard to maintain data integrity.
* Less performance on complex queries.

### Decision
The project requires the entities of the database to have well defined structures as well as well defined relationships with one another and as such the chosen DBMS was of a `relational type`.

Within the relational database model there are a lot of technologies to consider, to name a few:  
* Microsoft SQLServer
* Oracle
* MySql
* PosgreSQL

Upon inspection of the each one, `PosgreSQL` was the one that stood out, due to the particularity of geometric and geographic functionalities of the system. The project will require some calculations based on geographic coordinates of its users and `PosgreSQL` fits those requirements. 

### Server
There are several technological options on the Social Routing Service. This component has to support communication with the `DBMS` as well as communication with a `Client Application` while exposing its functionalities through an API. The considered technologies were:
* NodeJs 
* JVM

### Decision
`NodeJs` is built with a single threaded event loop model and this characteristic alone is enough to put it aside. The server side of the project will need to compute routes for multiple users at the same time, and considering this is a complex and time consuming task, concurrency will most likely be required. The `Java Virtual Machine` offers this option, and requires the less amount of research when compared with another less known (by us) technologies. 

We decided to work within the `JVM` environment. Next is which programming language to use and the choices we are considered were `Java` and `Kotlin`. For some of the reasons already stated in the Client Application and to keep the project consistent and avoid working in multiple languages and build tools we chose `Kotlin`. 


## References

* Document based database vs Relational Databases:
    * https://developer.couchbase.com/documentation/server/3.x/developer/dev-guide-3.0/compare-docs-vs-relational.html
    * https://medium.com/xplenty-blog/the-sql-vs-nosql-difference-mysql-vs-mongodb-32c9980e67b2