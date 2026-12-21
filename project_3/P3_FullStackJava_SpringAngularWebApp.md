# Project Instructions

## Project Overview

You will work as part of a development team to build a complete
full-stack web application.

Your application will consist of a Spring Boot REST API backend and an
Angular frontend that communicate through HTTP requests. The backend will
manage business logic, authentication, authorization, and data
persistence, while the frontend will provide a responsive and intuitive
user interface.

Your team is responsible for selecting the theme of the application. The
chosen theme should provide enough functionality to demonstrate
meaningful user interaction, secure authentication, CRUD operations, and
data relationships.

Examples include:

- Project Management
- Event Planning
- E-Commerce
- Social Media
- Fitness Tracking
- Learning Management
- Inventory Management
- Restaurant Ordering
- Travel Planning
- Library Management

The application should demonstrate modern full-stack development
practices while emphasizing clean architecture, maintainable code,
security, and collaboration.

This project will be completed in development teams (5-8 associates).
Team members should collaborate on the application's architecture, design,
implementation, testing, and documentation while using Git to manage
shared development.

Once the core requirements are complete, teams may pursue one or more of the
**Stretch Goals** described later in this document.

## Team Assignments (TBA)


## Tools and Technologies Used

### Required Technologies

- Java
- Spring Boot
- Spring Web
- Spring Data JPA
- Spring Security
- PostgreSQL
- Angular
- Angular CLI
- TypeScript
- HTML5
- CSS3 (or SCSS)
- Angular Router
- Angular HttpClient
- Angular Forms (Reactive Forms)
- RxJS
- Node.js + npm
- Maven or Gradle
- Git
- GitHub

### Required Concepts

- Object-Oriented Programming
- RESTful APIs
- Layered Architecture
- Spring Dependency Injection
- Entity Relationships
- Authentication and Authorization
- Password Hashing
- CRUD Operations
- Angular Standalone Components
- Angular Services and Dependency Injection
- Signals and Observables
- Client-side Routing and Route Guards
- HTTP Interceptors (e.g., attaching authentication tokens, handling errors)
- Form Validation
- State Management
- API Integration
- Unit Testing

## Suggested Architecture

### Angular Frontend

Responsibilities include:
- Providing the application's user interface through reusable standalone components
- Managing navigation and routing, including route guards for protected pages
- Managing client-side authentication state in a shared service
- Consuming backend REST APIs through Angular services and HttpClient
- Attaching authentication credentials and handling common errors with HTTP interceptors
- Validating user input with Reactive Forms
- Displaying application data and user feedback

### Controller Layer

Responsibilities include:
- Exposing REST endpoints
- Handling HTTP requests and responses
- Validating incoming requests
- Delegating business operations to the service layer
- Returning appropriate HTTP status codes

### Service Layer

Responsibilities include:
- Implementing business logic
- Managing authentication and authorization
- Validating application rules
- Coordinating multiple repository operations
- Processing application workflows

### Data Access Layer

Responsibilities include:
- Managing data persistence using Spring Data JPA
- Creating repository interfaces
- Retrieving and storing application data
- Managing entity relationships
- Supporting CRUD operations

### Model Layer

Responsibilities include:
- Defining application entities
- Managing entity relationships
- Representing business data
- Supporting persistence through JPA annotations

### Security Layer

Responsibilities include:
- Authenticating users
- Protecting secured endpoints
- Managing password hashing
- Enforcing authorization rules
- Configuring CORS so the Angular application can call the API
- Preventing unauthorized access

## Instructions

1. **Plan the Application**\
   Work with your team to select an application theme, identify the
   core entities, define project scope, and assign responsibilities.

2. **Set Up the Backend**\
   Create a Spring Boot application using Spring Web, Spring Data JPA,
   Spring Security, and PostgreSQL.

3. **Design the Database**\
   Design a relational database that supports the application's
   entities and relationships.

4. **Develop the REST API**\
   Implement REST endpoints that support authentication and CRUD
   operations for the application's primary resources.

5. **Implement Authentication**\
   Secure the application using Spring Security. Passwords must be
   securely hashed before being stored in the database, and protected
   endpoints should require authentication.

6. **Build the Angular Frontend**\
   Use the Angular CLI to develop a responsive Angular application built
   from standalone components, services, and the Angular Router, that
   communicates with the backend through REST APIs.

7. **Integrate the Frontend and Backend**\
   Connect the Angular application to the Spring Boot API using
   HttpClient, protect frontend routes with route guards, and ensure all
   functionality operates correctly across both applications.

8. **Validate and Test the Application**\
   Validate user input on both the frontend and backend, handle
   application errors gracefully, and create automated tests for
   critical backend functionality.

9. **Document the Project**\
   Create a README describing the project overview, architecture,
   technologies used, database design, API endpoints, installation,
   execution, testing, and team member contributions.

## User Stories

### Authentication

- US-01: As a user, I want to register for an account so that I can
  access the application.
- US-02: As a user, I want to log in securely so that I can access
  protected features.
- US-03: As a user, I want my password to be stored securely.
- US-04: As a user, I want to log out so that my session ends
  securely.

### User Management

- US-05: As a user, I want to manage my account information.
- US-06: As a user, I want my personal information to be protected
  from unauthorized users.

### Application Features

- US-07: As a user, I want to create new records within the
  application.
- US-08: As a user, I want to view existing records.
- US-09: As a user, I want to update records that I own or have
  permission to modify.
- US-10: As a user, I want to delete records that I own or have
  permission to remove.

### User Experience

- US-11: As a user, I want responsive navigation across pages.
- US-12: As a user, I want clear validation and error messages
  whenever an operation fails.
- US-13: As a user, I want the application to display loading
  indicators while requests are processing.

### Data Management

- US-14: As a user, I want application data to persist between
  sessions.
- US-15: As an application owner, I want data stored securely within a
  relational database.

## Project Requirements Checklist

- Project is built as a full-stack application consisting of a Spring
  Boot backend and Angular frontend with a clean, maintainable
  architecture.
- Backend implements layered architecture using Controllers, Services,
  Repositories, Models, and appropriate configuration.
- Application uses Spring Data JPA with PostgreSQL to manage data
  persistence and entity relationships.
- Application implements secure authentication and authorization using
  Spring Security, with passwords stored as hashed values.
- Angular frontend uses standalone components, services, route guards,
  and HttpClient to integrate successfully with the backend REST API
  and provide a responsive, intuitive user experience.
- Application implements all user stories while enforcing business
  rules, validation, exception handling, and appropriate HTTP
  responses.
- Application demonstrates clean, maintainable, and well-documented
  code following Java, Spring, TypeScript, and Angular best practices.
- Application includes a comprehensive suite of automated tests
  covering critical backend functionality.
- Project includes a complete README with architecture, setup
  instructions, API documentation, database configuration, and team
  member responsibilities.
- Project is maintained in a shared Git repository with meaningful
  commit history demonstrating consistent contributions from all team
  members.

---

## Stretch Goals

The following stretch goals are optional and should only be started once the
core requirements above are complete and working.

**Each stretch goal is independent.** A team may complete any one of them, any
combination, or all three, in any order. No stretch goal requires another to
have been completed first. Each is written to be built on top of the core
(monolithic) application described above. If your team does complete more
than one, you may combine them however makes sense (for example, deploying
your microservices to AWS), but this is not required.

For any stretch goal you complete, add a section to your README describing
what was built, how it works, how to run it, and any known limitations.

---

### Stretch Goal 1: Event Streaming with Apache Kafka

#### Overview

Add Apache Kafka to the application to provide a stream through which
message data is passed between parts of the system. Rather than performing
every follow-up action directly inside a REST request, the API publishes
events (for example, "record created", "record updated", "user registered")
to Kafka topics. One or more consumers subscribe to those topics and process
the messages independently, for example to build an activity feed, generate
user notifications, or record an audit history.

#### Additional Technologies
- Apache Kafka
- Spring for Apache Kafka
- Docker / Docker Compose (to run a local Kafka broker)

#### Additional Concepts
- Event-driven architecture
- Producers, consumers, topics, partitions, and consumer groups
- Message serialization (e.g., JSON)
- Asynchronous processing and eventual consistency
- Error handling and retries for message processing (e.g., a dead-letter topic)

#### Instructions
1. Run a Kafka broker locally (e.g., with Docker Compose) and document how to start it.
2. Define the events your application will publish, including each event's topic name and message structure.
3. Implement Kafka producers in the backend that publish an event when key operations occur (at minimum, create, update, and delete of a primary resource).
4. Implement at least one Kafka consumer that processes those events and produces a visible outcome, such as storing activity-feed entries or notifications that the API can return.
5. Expose the results of event processing through the REST API, and display them in the Angular frontend (e.g., an activity feed or notifications panel).
6. Make sure a failure to publish or process a message does not crash the application or corrupt core data, and that failed messages are handled in a defined way (logged, retried, or sent to a dead-letter topic).
7. Externalize Kafka connection settings in configuration.
8. Write tests for producer and consumer logic (e.g., with an embedded Kafka broker, Testcontainers, or mocks).

#### User Stories
- US-K01: As a user, I want to see a feed of recent activity related to my records so that I can keep track of what has changed.
- US-K02: As a user, I want to receive in-app notifications when something relevant to me happens so that I don't have to check manually.
- US-K03: As a user, I want my requests to complete quickly, even when follow-up processing is required, so that the application feels responsive.
- US-K04: As a developer, I want the API to publish events to Kafka when key operations occur so that other parts of the system can react without being tightly coupled to the API.
- US-K05: As a developer, I want consumers to process messages independently of the request that produced them so that slow or failing processing does not block users.
- US-K06: As a developer, I want messages that fail processing to be retried or sent to a dead-letter topic so that no event is silently lost.
- US-K07: As an application owner, I want a history of significant events so that changes to application data can be audited.

#### Stretch Goal 1 Checklist
- A Kafka broker can be started locally using documented steps.
- Event topics and message formats are defined and documented.
- The backend publishes events for key operations on at least one primary resource.
- At least one consumer processes events and produces a visible result in the Angular frontend.
- Publishing and consuming failures are handled without crashing the application or corrupting core data.
- Kafka configuration is externalized.
- Producer and consumer logic is covered by automated tests.

---

### Stretch Goal 2: Microservices Architecture with Service Discovery and Load Balancing

#### Overview

Refactor the monolithic Spring Boot backend into a microservices
architecture. The application's functionality should be split into
independently deployable services, each responsible for a single business
area. Services should locate each other through a service discovery server
rather than hard-coded addresses, and requests should be load balanced
across multiple running instances of a service. The Angular frontend should
communicate with the system through a single API gateway.

#### Additional Technologies
- Spring Cloud
- Spring Cloud Netflix Eureka (service discovery server and clients)
- Spring Cloud Gateway (API gateway)
- Spring Cloud LoadBalancer
- Spring Cloud OpenFeign or Spring's `RestClient` / `WebClient` (inter-service communication)
- Docker / Docker Compose (recommended, to run all services together)

#### Additional Concepts
- Microservices architecture and service boundaries
- Database-per-service
- Service registration and discovery
- Client-side load balancing
- API gateway routing
- Inter-service communication
- Fault tolerance (e.g., timeouts, retries, circuit breakers, fallbacks)
- Distributed authentication (e.g., validating tokens at the gateway and/or in each service)

#### Instructions
1. Identify service boundaries in your application, and split the backend into at least three business services (e.g., a user/authentication service and two domain services), plus the infrastructure services below. Document why you drew the boundaries where you did.
2. Give each business service its own database or schema, and remove direct database access between services.
3. Create a service discovery server, and register every service with it.
4. Create an API gateway that routes requests to services by their registered names. The Angular frontend should only call the gateway.
5. Implement at least one interaction where one service calls another, using the discovery server and client-side load balancing to locate the target service.
6. Run at least two instances of at least one service, and demonstrate that requests are distributed across them (e.g., by logging or returning the instance ID).
7. Make sure authentication and authorization continue to work across the gateway and services.
8. Handle failure of a downstream service gracefully (e.g., timeouts, fallbacks, and clear error messages) instead of allowing cascading failures.
9. Provide a documented way to start the full system (e.g., Docker Compose or a startup script).
10. Update automated tests so each service has its own tests, and add tests for inter-service communication where practical.

#### User Stories
- US-M01: As a user, I want the application to continue working the same way after the refactor so that the change in architecture is invisible to me.
- US-M02: As a user, I want the application to stay available if one instance of a service fails so that I can keep working.
- US-M03: As a user, I want a clear message if a feature is temporarily unavailable so that I understand what is happening.
- US-M04: As a developer, I want each business area to be its own service with its own data so that services can be developed, deployed, and scaled independently.
- US-M05: As a developer, I want services to register with and find each other through a discovery server so that service addresses do not need to be hard-coded.
- US-M06: As a developer, I want requests load balanced across multiple instances of a service so that load is distributed and capacity can be increased by adding instances.
- US-M07: As a developer, I want the frontend to use a single API gateway so that it does not need to know where each service runs.
- US-M08: As a developer, I want a failing service to be handled gracefully by the services that depend on it so that a single failure does not bring down the whole system.
- US-M09: As an application owner, I want authentication and authorization enforced consistently across all services so that data remains protected.

#### Stretch Goal 2 Checklist
- The backend is split into at least three business services with clearly documented boundaries and separate data stores.
- A service discovery server is running and all services register with it.
- An API gateway routes all frontend requests to the appropriate services.
- At least one service-to-service call uses service discovery and client-side load balancing.
- Load balancing across multiple instances of a service is demonstrated.
- Authentication and authorization work across the gateway and services.
- Downstream service failures are handled gracefully.
- The full system can be started using documented steps.
- Each service has automated tests.
- The README includes an updated architecture diagram showing services, the gateway, and the discovery server.

---

### Stretch Goal 3: Deployment to AWS

#### Overview

Deploy the full application to Amazon Web Services (AWS) so that it is
accessible over the internet. The Angular frontend, Spring Boot backend, and
PostgreSQL database should each be hosted using appropriate AWS services,
with configuration and credentials managed securely.

#### Additional Technologies
- Amazon Web Services (AWS)
- Amazon RDS for PostgreSQL (managed database)
- A backend hosting service, such as AWS Elastic Beanstalk, Amazon EC2, or Amazon ECS
- A frontend hosting service, such as Amazon S3 with Amazon CloudFront, or AWS Amplify Hosting
- AWS IAM (users, roles, and permissions)
- AWS Systems Manager Parameter Store or AWS Secrets Manager (for configuration and secrets)
- Docker (optional, if deploying containers)
- GitHub Actions (optional, for automated builds and deployments)

#### Additional Concepts
- Cloud hosting and managed services
- Environment-specific configuration (local vs. deployed)
- Secrets management
- Network security (security groups, restricting database access)
- HTTPS and CORS in a deployed environment
- Least-privilege access with IAM
- Logging and monitoring (e.g., Amazon CloudWatch)
- Cost awareness and resource cleanup
- Continuous integration and deployment (optional)

#### Instructions
1. Create a production configuration for both the backend and frontend, so that API URLs, database connection values, and secrets come from the environment rather than source code.
2. Provision a PostgreSQL database on Amazon RDS, and restrict network access so that only the backend can reach it.
3. Deploy the Spring Boot backend to an AWS hosting service of your choice, and confirm it connects to the RDS database.
4. Build the Angular application for production, and deploy it to an AWS static hosting service of your choice.
5. Configure CORS and any routing settings so that the deployed frontend can call the deployed backend and so that refreshing or deep-linking to an Angular route does not return an error.
6. Store database credentials and other secrets securely (e.g., Parameter Store, Secrets Manager, or environment variables in the hosting service). Never commit AWS access keys or other credentials to the repository.
7. Use IAM users or roles with only the permissions each team member or service needs.
8. Confirm that application logs are available for troubleshooting (e.g., in CloudWatch).
9. (Optional) Automate building and deploying the application with a CI/CD pipeline such as GitHub Actions.
10. Set up a billing alert or budget, use free-tier-eligible resources where possible, and document how to shut down or delete all resources when the project ends.

#### User Stories
- US-A01: As a user, I want to access the application from any browser over the internet so that I am not limited to a developer's machine.
- US-A02: As a user, I want my connection to the application to be secure so that my credentials and data are protected in transit.
- US-A03: As a user, I want to refresh the page or open a bookmarked link and still reach the right page so that the deployed application behaves like it did locally.
- US-A04: As a user, I want my data to persist in the deployed application so that my work is not lost between visits.
- US-A05: As a developer, I want configuration and secrets kept out of source code so that credentials are not exposed in the repository.
- US-A06: As a developer, I want the database reachable only by the backend so that it is protected from direct public access.
- US-A07: As a developer, I want access to application logs in the deployed environment so that I can diagnose problems.
- US-A08: As a developer, I want a documented (and optionally automated) deployment process so that any team member can deploy a new version.
- US-A09: As an application owner, I want cloud costs monitored and resources cleaned up when no longer needed so that the project does not incur unexpected charges.

#### Stretch Goal 3 Checklist
- The Angular frontend, Spring Boot backend, and PostgreSQL database are deployed to AWS and work together.
- The deployed application is reachable through a public URL, preferably over HTTPS.
- The RDS database is not publicly accessible and accepts connections only from the backend.
- All secrets and environment-specific values are externalized, and no credentials are committed to the repository.
- IAM permissions follow the principle of least privilege.
- Application logs are available in the deployed environment.
- A billing alert or budget is configured, and resource cleanup steps are documented.
- The README includes a deployment architecture diagram, the deployed URL, and step-by-step deployment instructions.
