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
        * pgJDBC v42.2.2-1 (`note: might not be necessary`)
        * psql ODBC v10.02.0000-1
    * Spatial Extensions: 
        * PostGIS 2.5 Bundle for PostgreSQL 11 (64 bit) v2.5.1 (`note: might not be necessary`)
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

The technologies used in the service of the system structure are:
    * Java Spring 
        * JPA (Java Persistent Application)
        * H2 (Java SQL Database)
        * Web (Servlet Web Application with Spring MVC and Tomcat)

To create a project with this configuration go the [Spring Initializr](social-routing) site and as dependencies add each one the components (JPA, H, Web).

* Build: `Gradle`.
* Language: `Kotlin`.
* Spring Boot: `2.1.3`.
* Group: `ps.g49`.
* Artifact: `social-routing-service`.
* Name: `social-routing-service`.
* Description: `Social Routing Service`.
* Package Name: `ps.49.socialroutingservice`.
* Packaging: `Jar`.
* Java Version: `8`.

# Client Application