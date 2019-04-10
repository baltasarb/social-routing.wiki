# Social Routing API

## Description
This page describes the Social Routing service API functionalities and specifications.

## Table of contents
* [Schema](#schema)
* [Authentication](#authentication)
* [Parameters](#parameters)
* [Errors](#errors)
* [HTTP Verbs](#http-verbs)
* [Hypermedia](#hypermedia)
* [Pagination](#pagination)
* [Cross Origin resource sharing](#cross-origin-resource-sharing)

## Schema

All API access is done over `HTTP` and accessed from `http://api.sr`. All the API data is sent and received in the `JSON` format.

### Summary Representation

A collection of resources will contain a summary version of each resource - a resource without all of its attributes. This happens to avoid performance problems when fetching a collection of resources that each contain many attributes. To fetch all the attributes of a resource a detailed representation must be fetched. 

For example, a collection of summary representations of routes will be received in the following request: `/api.sr/routes`. 

### Detailed Representation

When an individual resource is fetched the response contains all the attributes for that resource. The following request receives a response with a detailed representation: `/api.sr/routes/1`.

### Resource Representation

#### Person



#### Route



## Authentication

## Parameters
body of the request
header types

## Errors

There are x type of errors that the API can respond with.

```json
"error": {
    "code": number,
    "message" : text,
}

```

An response error contains a status code, a message and details.

400 404 409 500 etc

todo : board with error message and code meanings

## HTTP Verbs

| Verb     | Description                                                                                                                                                                                                                                                                                                  |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `HEAD`   | Can be issued against any resource to get just the HTTP header info.                                                                                                                                                                                                                                         |
| `GET`    | Used for retrieving resources.                                                                                                                                                                                                                                                                               |
| `POST`   | Used for creating resources.                                                                                                                                                                                                                                                                                 |
| `PATCH`  | Used for updating resources with partial JSON data. For instance, an Issue resource has `title` and `body` attributes. A PATCH request may accept one or more of the attributes to update the resource. PATCH is a relatively new and uncommon HTTP verb, so resource endpoints also accept `POST` requests. |
| `PUT`    | Used for replacing resources or collections. For `PUT` requests with no `body` attribute, be sure to set the `Content-Length` header to zero.                                                                                                                                                                |
| `DELETE` | Used for deleting resources.                                                                                                                                                                                                                                                                                 |
## Link Header

Includes pagination information. Reference can be seen [here](https://tools.ietf.org/html/rfc5988)

| Name    | Description                                                   |
| ------- | ------------------------------------------------------------- |
| `next`  | The link relation for the immediate next page of results.     |
| `last`  | The link relation for the last page of results.               |
| `first` | The link relation for the first page of results.              |
| `prev`  | The link relation for the immediate previous page of results. |

## Hypermedia
Some resources will have links to other resources. Either to a parent resource or to a detailed representation of a resource within a collection.

For example, a user resource might have a link to their created routes, which holds a collection of routes. That same collection might have a link to the profile of the person who created the routes.

## Pagination

Requests that return a collection of resources will be paginated to a default value of 5 resources. A specific page can be requested with the query parameter `?page={number}` and larger batches can be requested using the `?per_page={number}` parameter.

## Cross origin resource sharing

only with the social routing application