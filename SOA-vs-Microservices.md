Don't consider microservices unless you have a system that's too complex to manage as a monolith. Add new feature complexity cost has to be lower than in monolith. 
* For self development purpose project this can be overlooked
* Plane and Airport do need to be a separately hosted service

Greather than in Distributed Systems (SOA) Component / Service authonomy 
* separately hostable
* independent versioning
* independently deployable

Technology agnostic components
* This is met - API could be rewritten in Java, planes d not be aware what is behind HTTP and JSON communication

Good Combo with DDD
* Separate code review PDF attached

Things that did not surface themselves during this project (but to be considered when designing SOA/Microservice over Monolith): 
* Temporal coupling, scalability, Communication and network points of failures, zero downtime deployments, business authonomy deployments, project size and responsibilities per team assignment
