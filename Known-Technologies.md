## Zuul 
Zuul served as our API Gateway for our Staging Management System. For each client request that comes in, Zuul will delegate each to our microservices. Zuul acts as a reverse proxy and therefore when one user, or computer accesses our application, Zuul will distribute our requests to multiple services. In our case we have a user, interview and survey service.

## Eureka
Eureka acts as our Service Registry. This allows our microservices to register themselves so that others can discover them. Eureka has an individual heartbeat for each service to make sure that they are healthy. The heartbeats also ensure that the services are still up and running. 

## Ng Bootstrap
Bootstrap allowed us to achieve the desired aesthetic of our application. By implementing bootstrap, we were easily able to import ready-to-use modals, input fields and buttons amongst other components. 

## Angular 7
Our entire front end was built upon Angular. Specifically with Angular, we used HTML, SCSS and Typescript. Our styling was done with SCSS. The functionality of our DOM was done with Typescript and we were able to display our data with HTML. Within Angular we had components which each served a separate functionality. Using router links, we were able to able a single page application allowing for a smooth and faster website. 

## Spring Framework
The middle end of our application was done in Spring Boot. The application that was handed to us already included Spring Boot and so we didn't touch this side as much. But what Spring allowed us to achieve was enabling our microservice components as well as add any business logic. Whenever we have a client request to receive any information that is stored in the database, Spring was the physical connection to both. Our methods within Spring handled the requests and sent it off to our database to retrieve the information. 

## Cognito
Cognito was our way to authenticated security tokens. This makes it so that if a user logs in and then logs out, no other user is allowed to go into that user's session. Whenever a user tries to hit the backspace button after another user logs out, it won't allow that user to see the previous user's information. Also if a user tries to enter a component within our application by typing out the URI, it will simply redirect them back to the login page.

## Postgres
Postgres is what was used to manipulate our database. By using CRUD methods, we were able to create tables, specify columns, delete information if needed, and insert some initial values. We were able to achieve the manipulation of our data by using scripts. All of our information including all users, interviews and surveys are stored within our database.
* kenfeoin 

## Postman
We used Postman in order to test all of our endpoints. We shared a cognito file that tested out authenticated tokens, the search user by group method, add user to group as well as a few other methods. Postman was a easy way to tell if we were getting any status code errors without opening up the actual application.  

## JUnit
JUnit was used sporadically throughout our business logic. Several methods were tested using JUnit which would simply return a green color for success or a red for a failure. If the color red is returned then we are given detail as to what method went wrong and how many failures we got. 