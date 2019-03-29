# Table of Contents
* [Meeting 1, 8th of March](#meeting-1,-8th-of-march)
    * [Proposal Structure](#proposal-structure)
* [Meeting 2, 15th of March](#meeting-2,-15th-of-march)
   * [Route Characterization](#route-characterization)
    * [Route Storage](#route-storage)
    * [Route Searching](#route-searching)
    * [Project production](#project-production)
* [Meeting 3, 22nd of March](#meeting-3,-22nd-of-march)
    * [Hibernate and JPA](#hibernate-and-jpa)
    * [ER Diagram](#er-diagram)
    * [Hypermedia API](#hypermedia-api) 
    * [Github Issues](#github-issues)
    * [ToDO](#todo)
* [Meeting 4, 29th of March](#meeting-4,-29th-of-march)

# Meeting 1, 8th of March

## Topics
* [Proposal Structure](#proposal-structure)

### Proposal Structure
* Introduction reformatting
* The project structure should be called System Structure and the image should be updated.
* How the timeline should be initiated
* Generalize the project's idea instead of specifying functionalities (at this time).

# Meeting 2, 15th of March

## Topics
* [Route Characterization](#route-characterization)
* [Route Storage](#route-storage)
* [Route Searching](#route-searching)
* [Project production](#project-production)
* [Chosen Technologies](#chosen-technologies)

### Route characterization
* Route categories:
    * System defined.
    * Attributed to routes by users.
    * Helps to filter searched routes.
* Route predefined duration time:
    *  1 hour, half a day, full day.
* How to present the route to the client.

### Route Storage
* Search online for (DBMSs) optimized solutions related to geo locations.

### Route Searching
* Use user input to filter route searching:
    * reduces sample size of returned routes.

### Project Production
* Start by making a walking skeleton (minimalistic version of the system).

### Chosen Technologies
* Confirmed except DBMS if a better solution (instead of PostgreSQL) is found.

# Meeting 3, 22nd of March

## Topics
* [Hibernate and JPA](#hibernate-and-jpa)
* [ER Diagram](#er-diagram)
* [Hypermedia API](#hypermedia-api) 
* [Github Issues](#github-issues)
* [ToDO](#todo)

### Hibernate and JPA  
Too much work for little gain, SQL queries are not as controllable as required which is a disadvantage. `JDBI` suggested as an alternative.

### ER Diagram

To be changed. A switch from a 'pure' relational database to hybrid database should occur. PostgreSQL contains documental features: `PostgreSQL JSON`. 

### Hypermedia API

Not necessary to implement it, a simpler form of media should suffice due to the private nature of the API.

### Github Issues

Use at will but with caution, maximum 10 per week. Less than that desired.

### ToDo

* Study JDBI and implement the server in a minimalistic to test.
* Improve the `ER Diagram` with the new considerations.
* Think of a media form to export the data from the server. Consider always input and output model entities, never expose an entity as is.


# Meeting 4, 29th of March

## Topics
* Swipe on route suggested (right to accept left to decline)
* Screens (Search, Route Creation, User Profile, Live tracking)
* person searching and profile viewing
* shared input model (clientapp) and output model(server)
* progress report
* offline mode
* Persistencia dos dados em room (cache)
* estrutura jdbi