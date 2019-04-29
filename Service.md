# Table of Contents
* [Service Structure](#service-structure)
* [DBMS](#dbms)
* [Server](#server)
* [API](#api)

# Service Structure

![social-routing-service-structure](https://user-images.githubusercontent.com/14169943/54677824-9e9f5680-4afb-11e9-8f3f-ba33b34f23bc.PNG)

# DBMS

# ToDo
* ER Diagram
* Schema

## Schema

The main schema is `SocialRouting`.

# Server 

### RestController and Controller

# Jdbi


Initially the chosen technologies to handle the database communication were hibernate and jpa from spring data. Due to the lack of customization capabilities of sql queries this has been changed to the jdbi library, tat works on top of the jdbc driver.

This library allows for custom queries and allows for connection management.

# Modules Used
* jdbi
* jdbi3-kotlin
* jdbi3-postgres
#  API

Initially the API was to be built using the Json siren hypermedia but the private nature of the API and the fact that some siren functionalities do not fit the project's resource requirements this implementation was dropped in favor of a custom API design.

The resource representation is fully custom and the errors follow the `problem+json` standard.

More information about the API can be found [here](https://github.com/baltasarb/social-routing/wiki/Social-Routing-API).


