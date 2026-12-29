# Hands-On Microservices with Spring Cloud

Split a Spring Boot app into microservices in 12 hands-on labs: Spring Cloud Gateway, Eureka, load balancing, JWT at the gateway, circuit breakers, Zipkin and Config Server.

**Start here: [Hands-On Microservices with Spring Cloud on Java Pro Academy](https://javapro.academy/labs/microservices-with-spring-cloud/)**

Split a real Spring Boot application into microservices: the backend of Ladder Board, a Trello-style app. 12 hands-on labs cover service boundaries, calls between services with RestClient, Spring Cloud Gateway, Eureka service discovery, load balancing, security at the gateway, Resilience4j circuit breakers, Zipkin tracing and Docker Compose, on a real development machine, while the React frontend keeps working.

## How the labs work

- **Real environment:** Real Dev Machine with VSCodium, in your browser. Nothing to install.
- **Scenario-based:** every lab is a situation from work, not a list of commands to copy.
- **Check My Lab:** checks the real state of the machine and tells you what you got right and what is still missing.

## Modules

| # | Module | Labs |
|---|---|---|
| 1 | [Splitting the Monolith](https://javapro.academy/labs/microservices-with-spring-cloud/) | 4 |
| 2 | [One Front Door](https://javapro.academy/labs/microservices-with-spring-cloud/) | 4 |
| 3 | [Checkpoint A](https://javapro.academy/labs/microservices-with-spring-cloud/) | 1 |
| 4 | [When a Service Fails](https://javapro.academy/labs/microservices-with-spring-cloud/) | 2 |
| 5 | [Running It All](https://javapro.academy/labs/microservices-with-spring-cloud/) | 1 |

## All 12 labs

### 1. Splitting the Monolith

Split one Spring Boot application into services along its boundaries, each with its own database, and replace method calls and joins with HTTP calls.

| Lab | What you do | Level | Time |
|---|---|---|---|
| 1.1 [Pulling Out the First Service](https://javapro.academy/labs/microservices-with-spring-cloud/splitting-the-monolith/pulling-out-the-first-service/) | Running a second Spring Boot application beside the first from one multi-module build, giving it its own port, and writing an internal endpoint for notifications. | Intermediate | 35m |
| 1.2 [Calling Another Service over HTTP](https://javapro.academy/labs/microservices-with-spring-cloud/splitting-the-monolith/calling-another-service-over-http/) | Replacing a method call with an HTTP call using RestClient, reading a service's address from configuration, and keeping the caller working when the other service is down. | Intermediate | 35m |
| 1.3 [Splitting Users and Login from Boards](https://javapro.academy/labs/microservices-with-spring-cloud/splitting-the-monolith/splitting-users-and-login-from-boards/) | Moving login and users into a service of their own with its own database, and sharing the token secret between the service that signs and the service that checks. | Intermediate | 40m |
| 1.4 [Replacing a Join with a Service Call](https://javapro.academy/labs/microservices-with-spring-cloud/splitting-the-monolith/replacing-a-join-with-a-service-call/) | Replacing a JPA relationship to another service's data with an id, looking the data up over HTTP, and keeping the API's contract unchanged. | Intermediate | 40m |

### 2. One Front Door

Put Spring Cloud Gateway in front of the services, let them find each other with Eureka, spread load across instances, and check tokens once at the edge.

| Lab | What you do | Level | Time |
|---|---|---|---|
| 2.1 [One Front Door with Spring Cloud Gateway](https://javapro.academy/labs/microservices-with-spring-cloud/one-front-door/one-front-door-with-spring-cloud-gateway/) | Routing requests by path with Spring Cloud Gateway and answering CORS once, at the gateway, so the React frontend keeps one address and works unchanged. | Advanced | 35m |
| 2.2 [Service Discovery with Eureka](https://javapro.academy/labs/microservices-with-spring-cloud/one-front-door/service-discovery-with-eureka/) | Running a Eureka server, registering services, routing with lb:// and calling services by name with a load-balanced RestClient. | Advanced | 40m |
| 2.3 [Load Balancing with Spring Cloud LoadBalancer](https://javapro.academy/labs/microservices-with-spring-cloud/one-front-door/load-balancing-with-spring-cloud-loadbalancer/) | Running two instances of a service, spreading requests across them, and keeping traffic flowing when one stops or crashes. | Advanced | 40m |
| 2.4 [Security at the Gateway](https://javapro.academy/labs/microservices-with-spring-cloud/one-front-door/security-at-the-gateway/) | Validating the JWT at the gateway, passing the user's identity to the services in a header, and stripping a header a client could forge. | Advanced | 40m |

### 3. Checkpoint A

Build a feature that crosses the gateway and two services from a written spec.

| Lab | What you do | Level | Time |
|---|---|---|---|
| 3.1 [Challenge: A Route and a Service Call from a Spec](https://javapro.academy/labs/microservices-with-spring-cloud/checkpoint-a/challenge-a-route-and-a-service-call-from-a-spec/) | Building a notifications endpoint from a spec: a gateway route, identity from the gateway, a call to another service by name and a JPA store. | Advanced | 45m |

### 4. When a Service Fails

Keep callers fast when a service is slow or down, and follow one request across every service it touches.

| Lab | What you do | Level | Time |
|---|---|---|---|
| 4.1 [Timeouts and Circuit Breakers with Resilience4j](https://javapro.academy/labs/microservices-with-spring-cloud/when-a-service-fails/timeouts-and-circuit-breakers-with-resilience4j/) | Setting timeouts on an HTTP client and wrapping a call in a Resilience4j circuit breaker with a fallback, then watching it open and close. | Advanced | 40m |
| 4.2 [Tracing a Request Across Services with Zipkin](https://javapro.academy/labs/microservices-with-spring-cloud/when-a-service-fails/tracing-a-request-across-services-with-zipkin/) | Adding distributed tracing with Micrometer Tracing and Zipkin, finding one request's logs in every service, and reading where the time went. | Advanced | 35m |

### 5. Running It All

Run every service, its database, Zipkin and the frontend in Docker Compose, and prove the split application meets its original contract.

| Lab | What you do | Level | Time |
|---|---|---|---|
| 5.1 [The Whole Stack in Docker Compose](https://javapro.academy/labs/microservices-with-spring-cloud/running-it-all/the-whole-stack-in-docker-compose/) | Describing the services in one Compose file, passing each its configuration through the environment, publishing only the ports clients need, and running the contract check through the gateway. | Advanced | 45m |

## About

These labs are built by [Java Pro Academy](https://javapro.academy/). Browse every course at [javapro.academy/labs](https://javapro.academy/labs/) and the certification prep at [javapro.academy/certifications](https://javapro.academy/certifications/).
