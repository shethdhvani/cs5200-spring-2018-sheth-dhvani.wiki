# Online Movie Database and Social Network

Movies in USA generate 38 billion USD in revenue annually as of 2016. It is expected to reach 50 billion USD in 2020. Thus, movies being an important part of everyone's lives, it is also one of the most searched thing on internet. 

This project aims to merge the searching of movies and benefits of a social network. This website will serve as a one stop to finding all the details regarding a movie, and also allow users to express which movies and critics they like. 

Based on what type of user you are, you can perform different actions on the website. Summarized below are the various actions that you can perform based on the type of user that you are:

As an anonymous user, you can search for a movie and get all the information associated with that movie. You can see detailed information for a movie if required. You can view the reviews for a movie too.

As a fan, you can search for a movie and get all the information associated with that movie. If you are mesmerized by a movie, like that movie. You can also follow critic(s) whose reviews you enjoy the most. 

As a critic, you can write a review for a movie and give a rating to it. You can also follow other critics.

As an admin, you can create/view/update/delete fans, critics, movies, reviews, actors. You can also create/view/update/delete movie types and genres.

For getting the information for a movie, OMDb API will be used (http://www.omdbapi.com/). The OMDb API is a RESTful web service to obtain movie information. When a user is searching for a movie information, a REST API call will be made using the API key and the query terms.

For example: 
http://www.omdbapi.com/?s=gone%20with%20the%20wind&apikey=xxxxxxxx
(xxxxxxxx has to be replaced with an actual OMDb API key. The key can be obtained by signing up and its free for up to 1000 requests a day).

This results in retrieving all the movies with the title as "Gone with the wind". The results will be displayed to the user. For getting detailed information about a particular movie obtained in the result, the user can click on the movie title displayed. On the click, another REST API call will be made as below:

http://www.omdbapi.com/?t=gone%20with%20the%20wind&apikey=xxxxxxxx

This results in getting the information only about that particular movie.

If the IMDb Id for a movie is known, then there will be a option to search based on this Id. A REST API call as below will be used to get information about the movie based on IMDb Id:
http://www.omdbapi.com/?i=tt0083658&apikey=xxxxxxxx


P.S.: Movie here refers to a feature film or series.