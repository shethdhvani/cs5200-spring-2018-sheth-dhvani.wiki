## Class Diagram:

![](https://github.com/shethdhvani/cs5200-spring-2018-sheth-dhvani/blob/master/Class%20Diagram.jpg)

A user of the online movie database and social network can refer to any one of the below:
1. Fan
2. Critic
3. Admin
4. Anonymous user (not shown in class diagram as no information about this user needs to be stored)

_**A Fan can:**_
* Search for a movie and view information related to it
* Like one or more movies
* Follow one or more critics

_**A Critic can:**_
* Search for a movie and view information related to it
* Create/update/delete one or more reviews for one or more movies
* Follow other one or more critics

_**An Admin can:**_
* Create/view/update/delete one or more fans, critics, reviews, movies, actors
* Create/view/update/delete movie types (film, series) and genres

_**An Anonymous user can:**_
* View information about a movie and its reviews

Movies have actors and reviews associated with it. If a movie is deleted, so are all of its reviews. However, actors in those movie are not deleted as the same actors can be starring in some other movie(s).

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
