## What is Hibernate Configuration File?
Hibernate configuration file includes the database specific configurations that are required to begin database connection using hibernate framework. The configuration file is usually an XML document with the name hibernate.cfg.xml. We provide database credentials or JNDI resource information in the hibernate configuration XML file. Some other important parts of hibernate configuration file are Dialect information, so that hibernate knows the database type and mapping file or class details.

Here is a sample hibernate.cfg.xml file:
```xml
<!DOCTYPE hibernate-configuration PUBLIC
        "-//Hibernate/Hibernate Configuration DTD 3.0//EN"
        "http://www.hibernate.org/dtd/hibernate-configuration-3.0.dtd">
<hibernate-configuration>
    <session-factory>
        <!-- JDBC Database connection settings -->
        <property name="connection.driver_class">com.mysql.cj.jdbc.Driver</property>
        <property name="connection.url">jdbc:mysql://localhost:3306/hibernate_db?useSSL=false</property>
        <property name="connection.username">root</property>
        <property name="connection.password">root</property>
        <!-- JDBC connection pool settings ... using built-in test pool -->
        <property name="connection.pool_size">1</property>
        <!-- Select our SQL dialect -->
        <property name="dialect">org.hibernate.dialect.MySQL5Dialect</property>
        <!-- Echo the SQL to stdout -->
        <property name="show_sql">true</property>
        <!-- Set the current session context -->
        <property name="current_session_context_class">thread</property>
        <!-- Drop and re-create the database schema on startup -->
        <property name="hbm2ddl.auto">create-drop</property>
        <!-- dbcp connection pool configuration -->
        <property name="hibernate.dbcp.initialSize">5</property>
        <property name="hibernate.dbcp.maxTotal">20</property>
        <property name="hibernate.dbcp.maxIdle">10</property>
        <property name="hibernate.dbcp.minIdle">5</property>
        <property name="hibernate.dbcp.maxWaitMillis">-1</property>
        <mapping class="net.javaguides.hibernate.entity.Student" />
    </session-factory>
</hibernate-configuration>
```
Read more about Hibernate XML configuration file at http://www.javaguides.net/2018/11/hibernate-5-xml-configuration-example.html

In case you prefer to use Java-based configuration, check out more about hibernate Java-based configuration at http://www.javaguides.net/2018/11/hibernate-5-java-configuration-example.html
## What are possible ways to configure object-table mapping?
There are two ways to map Java object to a relational table:
1. Using XML based hibernate mapping
2. Annotation-based hibernate mapping

## What is Hibernate SessionFactory and How to Configure it?
SessionFactory is the factory class used to get the Session objects. SessionFactory is responsible to read the hibernate configuration parameters and connect to the database and provide Session objects. Usually, an application has a single SessionFactory instance and threads servicing client requests obtain Session instances from this factory.

The SessionFactory maintains services that Hibernate uses across all Session(s) such as second level caches, connection pools, transaction system integrations, etc.

The internal state of SessionFactory is immutable, so it’s thread safe. Multiple threads can access it simultaneously to get Session instances.


## Hibernate SessionFactory is a Thread Safe?
The internal state of SessionFactory is immutable, so it’s thread safe. Multiple threads can access it simultaneously to get Session instances.


## What is Hibernate Session and How to Get it?
A Session is used to get a physical connection with a database. The Session object is lightweight and designed to be instantiated each time an interaction is needed with the database. Persistent objects are saved and retrieved through a Session object.

Behind the scenes, the Hibernate Session wraps a JDBC java.sql.Connection and acts as a factory for org.hibernate.Transaction instances. It maintains a generally "repeatable read" persistence context (first level cache) of the application domain model.


## Hibernate Session is a Thread Safe?
Hibernate Session object is not thread safe, every thread should get its own session instance and close it after it’s work is finished.

## What is the difference Between openSession and getCurrentSession?
Hibernate SessionFactory getCurrentSession() method returns the session bound to the context. But for this to work, we need to configure it in hibernate configuration file. Since this session object belongs to the hibernate context, we don’t need to close it. Once the session factory is closed, this session object gets closed.

```xml
<property name="hibernate.current_session_context_class">thread</property>
```
Hibernate SessionFactory openSession() method always opens a new session. We should close this session object once we are done with all the database operations. We should open a new session for each request in multi-threaded environment.

There is another method openStatelessSession() that returns stateless session, for more details with examples please read Hibernate openSession vs getCurrentSession.
## What is difference between Hibernate Session get() and load() method?
1. The key difference between the get() and load() method is that load() method will throw an exception if an object with id passed to them is not found, but get() method will return null.

2. The second important difference is that load can return proxy without hitting the database unless required (when you access any attribute other than id) but get() always go to the database, so sometimes using load() can be faster than the get() method.

Usage: Use the load() method, if you know the object exists, and get() method if you are not sure about the object's existence.

## What is difference between Hibernate save(), saveOrUpdate() and persist() methods?
1. Hibernate save() method can be used to save entity to database. Problem with save() method is that it can be invoked without a transaction and if we have mapping entities, then only the primary object gets saved causing data inconsistencies. Also save returns the generated id immediately.

2. Hibernate persist() is similar to save() method with transaction. It’s better to use persist() method than save() method because we can’t use it outside the boundary of transaction, so all the object mappings are preserved. Also persist() method doesn’t return the generated id immediately, so data persistence happens when needed.

3. Hibernate saveOrUpdate() method results into insert or update queries based on the provided data. If the data is present in the database, update query is executed. We can use saveOrUpdate() without transaction also, but again you will face the issues with mapped objects not getting saved if session is not flushed. 

## Why we should not make Entity Class final?
Hibernate use proxy classes for lazy loading of data, only when it’s needed. This is done by extending the entity bean, if the entity bean will be final then lazy loading will not be possible, hence low performance.

## What are different types of caches available in Hibernate?
Caching is a mechanism to enhance the performance of a system. It is a buffer memorythat lies between the application and the database. Cache memory stores recently used data items in order to reduce the number of database hits as much as possible.

Hibernate provides 3 types of caching. 

1. Session Cache
    The session cache caches objects within the current session. It is enabled by default in Hibernate. Objects in the session cache reside in the same memory location. 

2. Second Level Cache

     The second level cache is responsible for caching objects across sessions. When this is turned on, objects will first be searched in the cache and if they are not found, a database query will be fired. Second level cache will be used when the objects are loaded using their primary key. This includes fetching of associations. Second level cache objects are constructed and reside in different memory locations. 

The second level cache is required to be configured with external cache provider like EhCache.


3. Query Cache

Query Cache is used to cache the results of a query. When the query cache is turned on, the results of the query are stored against the combination query and parameters. Every time the query is fired the cache manager  checks for the combination of parameters and query. If the results are found in the cache, they are returned, otherwise a database transaction is initiated.

## What is HQL and What are it’s Benefits?
Hibernate Query Language (HQL) is an object-oriented query language, similar to SQL, but instead of operating on tables and columns, HQL works with persistent objects and their properties. HQL queries are translated by Hibernate into conventional SQL queries, which in turns perform an action on a database.
Although you can use SQL statements directly with Hibernate using Native SQL, I would recommend using HQL whenever possible to avoid database portability hassles and to take advantage of Hibernate's SQL generation and caching strategies.

Hibernate query language is case-insensitive except for java class and variable names. So SeLeCT is the same as sELEct is the same as SELECT, but com.journaldev.model.Employee is not same as com.journaldev.model.EMPLOYEE.

The HQL queries are cached but we should avoid it as much as possible, otherwise we will have to take care of associations. However it’s a better choice than native sql query because of Object-Oriented approach.

Read more about HQL at http://www.javaguides.net/2018/11/hibernate-query-language-basics.html

## What are the benefits of Named SQL Query?
Hibernate Named Query helps us in grouping queries at a central location rather than letting them scattered all over the code.
Hibernate Named Query syntax is checked when the hibernate session factory is created, thus making the application fail fast in case of any error in the named queries.
Hibernate Named Query is global, means once defined it can be used throughout the application.

However one of the major disadvantage of Named query is that it’s hard to debug, because we need to find out the location where it’s defined.


## What is different states in Hibernate?
1. transient - New objects created in Java program but not associated with any hibernate Session are said to be in the transient state.
2. persistent - An object which is associated with a Hibernate session is called Persistent object. While an object which was earlier associated with Hibernate session but currently it's not associate is known as a detached object.
You can call save() or persist() method to store those object into the database and bring them into the Persistent state.

3. detached - You can re-attach a detached object to hibernate sessions by calling either update() or saveOrUpdate() method.

## Which are the Different Types of Relationships Available in Hibernate Mapping?
There are three different types of relationships that can be implemented in hibernate. They are:

One to One — It represents the one to one relationship between two tables.
One to Many/Many to One — It represents the one to many relationship between two tables.
Many to Many — It represents the many to many relationship between two tables.
