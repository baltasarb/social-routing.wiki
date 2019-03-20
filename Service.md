# Table of Contents
* [Service Structure](#service-structure)
* [DBMS](#dbms)
* [Server](#server)
* [ToDO](#todo)

# ToDo
* Exception handling
* Hypermedia
* Unit tests

# Service Structure

![social-routing-service-structure](https://user-images.githubusercontent.com/14169943/54677824-9e9f5680-4afb-11e9-8f3f-ba33b34f23bc.PNG)


# DBMS

* Schema

## Schema

The main schema is `SocialRouting`.

# Server 

### RestController and Controller

The @RestController annotation was introduced in Spring 4.0 to simplify the creation of RESTful web services. It’s a convenience annotation that combines @Controller and @ResponseBody – which eliminates the need to annotate every request handling method of the controller class with the @ResponseBody annotation.

##  API

The API exposes the server functionality to the client. 

* [Methods](#methods)
* [Hypermedia](#hypermedia)

### Methods

* [Get](#get)
* Post
* Put
* Delete

#### Get

The method get should return a resource from the server.

### Hypermedia

#### Siren Sample
```json
{
  "class": [ "order" ],
  "properties": { 
      "orderNumber": 42, 
      "itemCount": 3,
      "status": "pending"
  },
  "entities": [
    { 
      "class": [ "items", "collection" ], 
      "rel": [ "http://x.io/rels/order-items" ], 
      "href": "http://api.x.io/orders/42/items"
    },
    {
      "class": [ "info", "customer" ],
      "rel": [ "http://x.io/rels/customer" ], 
      "properties": { 
        "customerId": "pj123",
        "name": "Peter Joseph"
      },
      "links": [
        { "rel": [ "self" ], "href": "http://api.x.io/customers/pj123" }
      ]
    }
  ],
  "actions": [
    {
      "name": "add-item",
      "title": "Add Item",
      "method": "POST",
      "href": "http://api.x.io/orders/42/items",
      "type": "application/x-www-form-urlencoded",
      "fields": [
        { "name": "orderNumber", "type": "hidden", "value": "42" },
        { "name": "productCode", "type": "text" },
        { "name": "quantity", "type": "number" }
      ]
    }
  ],
  "links": [
    { "rel": [ "self" ], "href": "http://api.x.io/orders/42" },
    { "rel": [ "previous" ], "href": "http://api.x.io/orders/41" },
    { "rel": [ "next" ], "href": "http://api.x.io/orders/43" }
  ]
}
```

#### Person
```json
{
  "class": [ "person" ],
  "properties": { 
      "firstName": "firstName", 
      "lastName": "lastName",
      "email": "email@useremail.com"
  },
  "entities": [ //uri adressable resource
    { 
      "class": [ "createdRoutes", "collection" ], 
      "rel": [ "http://x.io/rels/order-items" ], 
      "href": "http://api.sr/persons/{id}/routes/created"
    },
    {
      "class": [ "usedRoutes", "collection" ],
      "rel": [ "http://x.io/rels/order-items" ], 
      "href": "http://api.sr/persons/{id}/routes/created",      
    }
  ],
  "actions": [
    {
      "name": "add-item",
      "title": "Add Item",
      "method": "POST",
      "href": "http://api.x.io/orders/42/items",
      "type": "application/x-www-form-urlencoded",
      "fields": [
        { "name": "orderNumber", "type": "hidden", "value": "42" },
        { "name": "productCode", "type": "text" },
        { "name": "quantity", "type": "number" }
      ]
    }
  ],
  "links": [
    { "rel": [ "self" ], "href": "http://api.sr/persons/{id}" },
  ]
}
```

