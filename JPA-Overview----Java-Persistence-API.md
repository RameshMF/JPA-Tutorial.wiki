The Java Persistence API (JPA) is a specification of Java. It is used to persist data between Java object and relational database. JPA acts as a bridge between object-oriented domain models and relational database systems.

JPA defines only specifications, it does not provide an implementation.

JPA implementation is provided as a reference implementation by the vendors developing O/R Mapper such as Hibernate.

The reference implementation provided by the vendors developing O/R Mapper is called JPA Provider.

## JPA Providers
JPA is an open source API, therefore various enterprise vendors such as Oracle, Redhat, Eclipse, etc. provide new products by adding the JPA persistence flavor in them. Some of these products include:

Hibernate, EclipseLink, TopLink, Spring Data JPA, etc.

## What is ORM?
The term Object/Relational Mapping refers to the technique of mapping data from an object model representation to a relational data model representation (and vice versa).
For example, let's look at below diagram shows mapping between Student java model and database relational student table.

## O/R Mapping of JPA
Mapping of Java objects to the relational database records at the time of using JPA is as follows:

diagram here

### Basic JPA terminology
The basic terminology of JPA is described below.

	
1. Entity class - A Java class representing the records in the relational database. The class with @javax.persistence.Entity annotation is an Entity class.

2. EntityManager - An interface which provides API necessary for managing the lifecycle of an entity. Using methods of javax.persistence.EntityManager, the application handles the relational database records as Java objects. When using Spring Data JPA, this interface is usually not used directly; however, if it is necessary to generate a query that cannot be expressed using the Spring Data JPA mechanism, then this interface can be used to fetch the entity.

3. TypedQuery
An interface which provides API for searching an entity. Using methods of javax.persistence.TypedQuery, the application searches for the entity matching the specified conditions other than ID.When using Spring Data JPA, this interface is usually not used directly; however, if it is necessary to generate a query that cannot be expressed using Spring Data JPA mechanism, then this interface can be used to search the entity. The method for directly operating (updating or deleting) the entity of persistence layer (DB) matching the conditions, is also provided in this interface.

4. PersistenceContext - Area for managing entities. The life cycle of an entity that is fetched or created through EntityManager is managed by storing that entity in this area. The entity managed in this area is referred to as “Managed Entity”.This area cannot be directly accessed from the application. Apart from “Managed” entity, the other states of entity are “New”, “Removed” and “Detached”.

5. find method - Method for fetching “managed” entity. If the entity corresponding to the ID does not exist in PersistenceContext, get (SELECT) the records stored in the relational database and create a “managed” entity.

6. persist method - Method for setting “new” entity created in the application, to “managed” entity. It is a method of EntityManager and all the operations performed to INSERT the records in the relational database are accumulated in PersistenceContext (and later reflected to the database at the time of transaction commit or when the flush method of EntityManager is called).

7. merge method - Method for setting the “detached” entity which is not managed in PersistenceContext, to “managed” entity. It is a method of EntityManager and the all operations performed to UPDATE the records stored in a relational database are accumulated in PersistenceContext (and later reflected to the database at the time of transaction commit or when the flush method of EntityManager is called).However, if the record matching the ID does not exist in the relational database, then INSERT is executed instead of UPDATE.

8. remove method - Method for setting the “managed” entity to “removed” entity. It is a method of EntityManager and all the operations performed to DELETE the records stored in a relational database are accumulated in PersistenceContext.

9. flush method - Method for forcibly reflecting the operations performed for the entity managed in PersistenceContext to the relational database.It is a method of EntityManager and the accumulated un-reflected operations are reflected in the relational database.Normally, operations are reflected to the relational database only when a transaction is committed; however, flush method is used when the operation needs to be reflected in the database before committing a transaction.