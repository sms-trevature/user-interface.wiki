### Zuul 
Zuul served as our API Gateway for our Staging Management System. For each client request that comes in, Zuul will delegate each to our microservices. Zuul acts as a reverse proxy and therefore when one user, or computer accesses our application, Zuul will delegate our requests to multiple services. In our case we have our user, interview and survey service.

### Eureka
Eureka acts as our Service Registry. This allows our microservices to register themselves so that others can discover them. Eureka has an individual heartbeat for each service to make sure that they are healthy. The heartbeats also ensure that the services are still up and running. 

### Ng Bootstrap
Bootstrap allowed us to achieve the desired aesthetic of our application. By implementing bootstrap, we were easily able to import ready-to-use modals, input fields, buttons amongst other components. 

### Angular 7
Our entire front end was built upon Angular. Specifically with Angular, we used HTML, SCSS and Typescript. Our styling was done with SCSS. The functionality of our DOM was done with Typescript and we were able to display our data with HTML. Within Angular we had components which each served a seperate functionality. Using routerlinks, we were able to able a single page application allowing for a smooth and faster website. 

### Spring Framework
The middle end of our application was done in Spring Boot. The application that was handed to us already included Spring Boot and so we didn't touch this side as much. But what Spring allowed us to achieve was enabling our microservice components as well as add any business logic. Whenever we have a client request to recieve any information that is stored in the database, Spring was the physical connection to both. Our methods within Spring handled the requests and sent it off to our database to retrieve the information. 

### Cognito
Cognito was our authenticated security tokens.

### Postgres
Postgres is what was used to manipulate our database. By using CRUD methods, we were able to create tables, specify columns, delete information if needed, and insert some initial values. We were able to achieve the manipulation of our data by using scripts. 
