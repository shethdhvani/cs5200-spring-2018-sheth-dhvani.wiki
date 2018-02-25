Class Diagram:

A user of the online movie database and social network can refer to any one of the below:
1. Fan
2. Critic
3. Admin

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

Movies have actors and reviews associated with it. If a movie is deleted, so are all of its reviews. However, actors in those movie are not deleted as the same actors can be starring in some other movie(s).

