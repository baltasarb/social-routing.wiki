Table of contents
* [Schemas](#schemas)
* [Relations](#relations)

#  API

# Schemas
* [Update Route](#update-route)

# Relations
* [Route Collection](#route-collection)

## Route Collection

The API exposes the server functionality to the client application. 

* [Methods](#methods)
* [Resources](#resources)

## Methods

* [Get](#get)
* [Post](#post)
* [Put](#put)
* [Delete](#delete)

### Get

Used to retrieve a resource which contains a person, route or collection of routes.

### Post

Used to create either a new user or new route resource.

### Put

Used to modify a route resource. User info is made available by google sign in so it is not updatable.

### Delete

Used to delete a route or user account resource.

## Resources

* [Person](#person)
* [Route](#route)

### Person

#### Person: `/persons/{identifier}`   


```json
{
    "class": [
        "person"
    ],
    "properties": {
        "identifier": "text",
        "name": "text",
        "email": "text"
    },
    "entities": [
        {
            "class": [
                "route",
                "collection"
            ],
            "rel": [
                "https://github.com/baltasarb/social-routing/wiki/API#Relations#routeCollection"
            ],
            "links": [
                {
                    "rel": [
                        "self"
                    ],
                    "href": "http://{host}:{port}/api.sr/persons/{id}/createdRoutes"
                }
            ]
        }
    ],
    "actions":[
        {
            "name": "delete-person",
            "title": "Delete Person",
            "method": "DELETE",
            "href": "http://{host}:{port}/api.sr/persons/{identifier}",
            "type": "application/x-www-form-urlencoded"//TODO-------------------
        }
    ],
    "links": [
        {
            "rel": [
                "self"
            ],
            "href": "http://{host}:{port}/api.sr/persons/{id}"
        }
    ]
}
``` 

#### Routes created by a person: `/persons/{identifier}/createdRoutes`
  
 ```json
{
    "class": [
        "route",
        "collection"
    ],
    "properties": {
        "page": "int",
        "total": "int",
        //category or other parameters here??
    },
    "entities":[
        {
            "class": [
                "route"
            ],
            "rel": [
                "https://github.com/baltasarb/social-routing/wiki/API#Relations#route"
            ],
            "links": [
                {
                    "rel": [
                        "self"
                    ],
                    "href": "http://{host}:{port}/api.sr/routes/{id}"
                }
            ]
        }
    ]
    "links": [
        {
            "rel": [
                "self"
            ],
            "href": "http://{host}:{port}/api.sr/person/{id}/createdRoutes"
        }
    ]
}
``` 

### Route

#### Single route: `/routes/{identifier}`
 
 
```json
{
    "class": [
        "route"
    ],
    "properties": {
        "identifier": "text",
        "location":"text",
        "name": "text",
        "description": "text",
        "classification": "number",
        "duration": "number",
        "dateCreated": "date",
        "ownerIdentifier" : "text",
        "points" : [// embedded entity or property?
            {
                "latitude": "number",
                "numberitude": "number"
            }
        ]
    },
    "actions":[       
        {
            "name": "update-route",
            "title": "Update Route",
            "method": "PUT",
            "href": "http://{host}:{port}/api.sr/persons/{id}",
            "type": "application/json",
            "schema" : "https://github.com/baltasarb/social-routing/wiki/API/Schemas#update-route"
        },
        {
            "name": "delete-route",
            "title": "Delete Route",
            "method": "DELETE",
            "href": "http://{host}:{port}/api.sr/persons/{id}",
        }
    ],
    "links": [
        {
            "rel": [
                "self"
            ],
            "href": "http://{host}:{port}/api.sr/routes/{id}"
        }
    ]
}
``` 

#### Search route: `/routes/search?{queryParameters}` 
 
 ```json
{
    "class": [
        "route",
        "collection"
    ],
    "properties": {
        "page": "int",
        "total": "int",
        //category or other parameters here??
    },
    "entities":[
        {
            "class": [
                "route"
            ],
            "rel": [
                "https://github.com/baltasarb/social-routing/wiki/API#Relations#route"
            ],
            "links": [
                {
                    "rel": [
                        "self"
                    ],
                    "href": "http://{host}:{port}/api.sr/routes/{id}"
                }
            ]
        }
    ]
    "links": [
        {
            "rel": [
                "self"
            ],
            "href": "http://{host}:{port}/api.sr/routes/search?{queryParameters}"
        }
    ]
}
``` 

# Relations

## createdRoutesCollection