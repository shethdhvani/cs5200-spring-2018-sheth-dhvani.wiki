## Class Diagram:

![](https://github.com/shethdhvani/cs5200-spring-2018-sheth-dhvani/blob/master/Class%20Diagram.jpg)

A user of the online movie database and social network can refer to any one of the below:
1. Fan
2. Critic
3. Admin
4. Anonymous user (not shown in class diagram as no information about this user needs to be stored)

_**A Fan can:**_
* Search for a movie and view information related to it (detailed information and all reviews)
* Like one or more movies
* Follow one or more critics

_**A Critic can:**_
* Search for a movie and view information related to it (detailed information and all reviews)
* Create one or more reviews for one or more movies
* Update/delete one or more reviews for one or more movies that are created by self
* Follow one or more other critics

_**An Admin can:**_
* Create/view/update/delete one or more fans, critics, reviews, movies, actors
* Create/view/update/delete movie types (film, series) and genres

_**An Anonymous user can:**_
* View information about a movie and its reviews

Thus we have Fan, Critic and Admin classes that are specialized classes of Person class.

Movies have actors and reviews associated with it. If a movie is deleted, so are all of its reviews. Thus, this is shown as composition in the class diagram. However, actors in those movie are not deleted as the same actors can be starring in some other movie(s). Thus, this is shown as aggregation in the class diagram.

There is an association between Fan and Critic described as 'follows' as Fan can follow Critic. There is a self reference in the form of Critic can 'follow' another Critic. A Fan is associated with Movie in the form of 'likes' i.e. a Fan can like a Movie. A Critic is associated with a Movie in the form of 'writes' i.e. a Critic writes a Review for a Movie. 

MovieType and Genre are enumerations.


## Sequence Diagrams:

1. Users to users: Shows the interaction between a fan and a critic and between critics

![](https://github.com/shethdhvani/cs5200-spring-2018-sheth-dhvani/blob/master/User%20to%20User%20Sequence%20Diagram.jpg)

2. Users to domain objects: 

Shows the interaction between a critic and review, movies

![](https://github.com/shethdhvani/cs5200-spring-2018-sheth-dhvani/blob/master/User%20to%20Domain%20Sequence%20Diagram%201.jpg)

Shows the interaction between a fan and movie

![](https://github.com/shethdhvani/cs5200-spring-2018-sheth-dhvani/blob/master/User%20to%20Domain%20Sequence%20Diagram%202.jpg)

3. Domain objects to domain objects: Movies are associated with reviews and actors. 

Shows the interaction between critic and review and thus movie

![](https://github.com/shethdhvani/cs5200-spring-2018-sheth-dhvani/blob/master/Domain%20to%20Domain%20Sequence%20Diagram.jpg)

4. System to API: Shows the interaction between system and API

![](https://github.com/shethdhvani/cs5200-spring-2018-sheth-dhvani/blob/master/System%20to%20API%20Sequence%20Diagram.jpg)

P.S.: Movie here refers to a feature film or series.

* Users: Fan, Critic, Admin, Anonymous User.
* Domain Objects: Movie, Review, Actor.
* A relation between users: Fan follows Critic, Critic follows Critic.
* A relation between domain objects: Movies have zero or more Reviews. Actors can be associated with one or more Movies.
* A relation between users and domain objects: Critic writes Review for a Movie. Fans likes Movies.
* One to many relation: Movies have Reviews. Movies has Actors.
* Many to many relation: Critic reviews many movies and a movie is reviewed by many critics.
