# Table of Contents
* [Database Management System](#database-management-system)
* [Service](#service)
* [Client Application](#client-application)

# Database Management System

The chosen DBMS was `PostgreSQL` due to the possibility of distance and route calculations provided by the geography library included in it.

## Installation

* The chosen installation was the certified by EnterpriseDB and can be found [here](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads).

* Once the installation completes, the following components should be installed using the `Stack Builder`:
    * Database Drivers:
        * pgJDBC v42.2.2-1
    * Spatial Extensions: 
        * PostGIS 2.5 Bundle for PostgreSQL 11 (64 bit) v2.5.1 (`Note: still undefined at this time if it is indeed necessary`)
* Launch the application pgAdmin to use PostgreSQL.

### pgAdmin

#### Create a database
* `Object` (navigation bar)
* `Create`
* `Database`
* `Save`

#### Create Script
* Right click the database or the schema and click `Create Script`. This is used on database creation.

### Create a Query
* Right click the database or schema and left click `Query Tool`.
* To save a query insert the name of the file in the path after the path is decided.
* Every file <b>must</b> have the extension `.sql`. 

# Service

# Client Application