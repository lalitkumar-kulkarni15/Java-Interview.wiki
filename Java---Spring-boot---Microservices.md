# Preparation material links - 

1) Amigos code - https://www.youtube.com/c/amigoscode/videos
2) Tech Primers - https://www.youtube.com/c/TechPrimers/videos
3) Java Brains - https://www.youtube.com/c/JavaBrainsChannel/videos
4) In 28 minutes - https://www.youtube.com/user/rithustutorials/videos
5) Javascript by Akshay Saini - https://www.youtube.com/c/akshaymarch7/videos
6) Javascript by Maximillian - https://www.youtube.com/c/Academind/videos
7) AWS Cloud by Stephane Marek - https://www.youtube.com/c/StephaneMaarek/videos
8) Data structures and Algorithms - https://leetcode.com/
9) System Design by Alex Xu - https://bytebytego.com/

#  Core Java

1) List down all the features that were added in the major version 1.8
2) Explain what functional interfaces are? Why were functional interfaces introduced?
3) If we can add non abstract methods in a functional interface, now what is the difference between an abstract class 
   and an interface after 1.8 since both can do the same. In which scenarios would you consider an abstract class and
   in which scenarios would you consider an interface?
4) What is a diamond problem ? Since we can add non abstract methods in a functional interface, how would we resolve a 
   diamond problem since java 1.8.
5) What is a predicate and bi-predicate? Explain its application and usage?
6) Explain Functions, Bi functions ? Explain its applications and usage?
7) Explain reduce function? Explain its applications and usage?
8) Explain how streams work? What are intermediate and terminal operations?
9) Explain difference between Map and Flat map in streams?
10) Explain the usage of Optional ? 
11) Explain all the collection API improvements in 1.8?
12) Explain all the concurrency API improvements in 1.8?
13) Explain all the Java IO improvements in 1.8?
14) Explain usage and application of parallel stream?
15) Explain the usage and application of spliterator? When spliterator should be used w.r.t. data volumes?
16) Explain jvm memory model modifications in 1.8. Example - Permgen space.
17) Explain supplier and consumer.
18) Explain Java stream short circuiting operations . Example - limit() etc.
19) Explain the limitations of Java stream API with examples.
20) Explain java access modifiers. ( Some tricky questions around it ).
21) Explain composition and aggregation in Java?
22) Explain Exception call hierarchy. Checked exceptions and Runtime exceptions with examples.
23) Explain Thread Local, Executor framework for multi threading operations.
24) Explain callable future.
25) Explain JVM architecture and memory model.
26) Explain the difference between JDK, JRE, and JVM.
27) Explain types of classloaders and how the class is loaded in the memory?
28) Explain the concept of immutability? How to create custom immutable objects?
29) ** All typical questions related to collections ** 
30) How to sort an arraylist based on 2 parameters using Stream.
31) How to remove duplicates from a collection based on custom parameter.
32) When to use an arraylist and when to use a linked list.
33) Typical questions on method overloading and method overriding.
34) Can we override static methods? What is method hiding?
35) Typical questions on Generics.
36) Explain what are the new features which got added from JDK 8 to 17?

< W.I.P.>

# Unit testing  

1) What is the difference between mock and spy?
2) How to mock private and static methods.
3) How to mock void methods.
4) How to verify exceptions thrown and assert error code / error description.
5) Explain how to write unit tests for rest controllers. / REST service.

< W.I.P.>

# Spring boot 

1) How to change the default server in spring boot? ( For excluding tomcat and using any other server ) 
2) Explain the design of centralized exception handlers in spring for REST API. ( Global exception handler ) 
3) Difference between @PathVariable and @RequestParam and @QueryParam.
4) How to validate the Request body incoming to the POST / PUT API?
5) Explain where and how we can use AOP in typical spring boot application?
6) Explain the difference between PUT and POST? Difference between PUT and PATCH?
7) How to achieve pagination in REST API?
8) Explain the usages of HTTP Status code . List down the http status codes and its usages.
9) What is content negotiation? How is it handled?
10) How will you secure a REST API?
11) Difference between Oauth 2 and JWT?
12) What is a bearer token and how is it used?
13) Explain inbuilt interfaces in spring security?
14) Explain various types of repositories ( Example - JPa Repository, CRUD Repository ) and 
    differences between them?
15) Explain the differences between get() and load() method? When to use which ?
16) How to write custom sql queries using Spring Data Jpa?
17) Explain the difference between SQL query and names queries?
18) How to write named queries in spring data jpa?
19) Explain n+1 problem in Hibernate.

< W.I.P.>

# Microservices 

1) Explain the need for microservices design pattern? Objectives to achieve with this pattern?
2) Advantages and disadvantages of microservices?
3) Explain the front controller pattern . Explain API Gateway?
4) Explain the typical architecture of microservices.
5) Why do we need service registry?
6) What is Hysterix and why do we need it? Explain circuit breaker design pattern and its applications with examples?
7) Explain horizontal and vertical scaling in microservices.
8) Explain log aggregation techniques in microservices? How log tracing is done in microservices? ( Spring cloud sleauthe ).
9) Explain design patterns - CQRS and SAGA.
10) How data consistency is maintained in microservices architecture since we usually cannot have ACID transactions.
11) How BDD and DDD is used for designing microservices? What techniques are used to break down a monolith to microservices?
12) How log analytics is integrated with microservices to monitor logs and have alerts?
13) How microservices communicate with each other? Options? Explain Feighn client vs Rest template . Explain option of Rabbit MQ / Kafka???
14) Explain 12 factor app?

< W.I.P.>

# Dev-Ops

1) Explain the deployment model of microservices?
2) Explain various PASS solution options for deployment of microservices . Example - OpenShift, Pivotal cloud foundry.
3) How can we use Kubernetes to deploy and orchestrate microservices.
4) Explain kubernetes architecture.
5) Explain configuration structure of kubernetes.
6) Explain auto scaler in k8s ( Kubernetes ) .
7) Explain the concept of configMap in Kubernetes.
8) How docker helps in microservices?
9) Explain steps to create a simple docker file for microservices with spring boot / Java?
10) Explain how Docker works?
11) Explain docker commands? Example - docker ps etc.
12) Explain what is a container registry. What is a docker hub?

< W.I.P.>

# CI-CD Pipeline 

1) Explain the design of typical CI-CD pipeline for spring boot microservices. Options available? And its comparison?
   Exmaple - Jenkins / Git Lab. Advantages / Disadvantages?
2) Explain all the quality gates for the CI / CD pipeline. Exmaple - Sonar , security scans etc.
3) Explain configurations for creating end to end CI-CD pipeline?

< W.I.P.>

# Practice problems 

1) Problems using int stream, double stream , long stream. Integer manipulations using stream.  

< W.I.P.>