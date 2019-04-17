# Table of Contents
* [Service Structure](#service-structure)
* [DBMS](#dbms)
* [Server](#server)
* [API](#api)
* [ToDO](#todo)

# ToDo
* categories in server

* Exception handling
* Hypermedia
* Unit tests
* Exceptions
* Http responses
* Pagination
* input model to  model conversion
* Model to Output model conversion
* SQL connection 
* Tests
* SQL queries on separated folder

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

The @RestController annotation was introduced in Spring 4.0 to simplify the creation of RESTful web services. It’s a convenience annotation that combines @Controller and @ResponseBody – which eliminates the need to annotate every request handling method of the controller class with the @ResponseBody annotation.

#  API

Initially the API was to be built using the Json siren hypermedia but the private nature of the API and the fact that some siren functionalities do not fit the project's resource requirements this implementation was dropped in favor of a custom API design.

The resource representation is fully custom and the errors follow the `problem+json` standard.

More information about the API can be found [here](https://github.com/baltasarb/social-routing/wiki/Social-Routing-API).


