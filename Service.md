# Table of Contents
* [Service Structure](#service-structure)
* [DBMS](#dbms)
* [Server](#server)
* [API](#api)
* [ToDO](#todo)

# ToDo
* Exception handling
* Hypermedia
* Unit tests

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

The API exposes the server functionality to the client application. 

* [Methods](#methods)
* [Resources](#resources)

## ToDo
* Exceptions
* Http responses
* Pagination
* input model to  model conversion
* Model to Output model conversion
* SQL connection 
* Tests
* SQL queries on separated folder

## Methods

* [Get](#get)
* [Post](#post)
* [Put](#put)
* [Delete](#delete)

### Get

Used to retrieve a resource which contains a person, route or collection of routes.

### Person

`url`: `http://host:port/api.sr/persons/{personIdentifier}`


```json
{
  "identifier": "string",
  "rating" : "double",
  "name": "string",
  "created_routes": "http://host:portname/api.sr/persons/{personIdentifier}/createdRoutes?page=1",
  "performed_routes": "http://host:portname/api.sr/persons/{personIdentifier}/performedRoutes?page=1"
}
```

##### Routes Created by Person

`url`: `http://host:portname/api.sr/persons/{personIdentifier}/createdRoutes?page=1`

```json
"collection":[
  {
    "identifier": "long",
    "location": "string",
    "name": "string",  
    "classification": "double",
    "categories": ["string"],
    "detailed_route": "http://host:port/api.sr/routes/{routeIdentifier}"
  }
]
```

##### Routes Performed by Person

`url`: `http://host:portname/api.sr/persons/{personIdentifier}/performedRoutes?page=1`

```json
"collection":[
  {
    "identifier": "long",
    "location": "string",
    "name": "string",  
    "classification": "double",
    "categories": ["string"],
    "detailed_route": "http://host:port/api.sr/routes/{routeIdentifier}"
  }
]
```

#### Detailed Route

`url`: `http://host:port/api.sr/routes/{routeIdentifier}`

```json
{
  "identifier": "long",
  "location": "string",
  "name": "string",
  "description":"string",
  "classification": "double",
  "categories": ["sea", "desert", "etc"],
  "duration":"long",
  "date_created": "date",
  "points": [
    {
      "latitude":"double",
      "longitude":"double"
    }
  ]
}
```


#### Post

Used to create either a new user or new route resource.

### Put

Used to modify a route resource. User info is made available by google sign in so it is not updatable.

### Delete

Used to delete a route or user account resource.

## Resources

* [Person](#person)
* [Route](#route)





