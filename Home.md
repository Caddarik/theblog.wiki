# TheBlog documentation

theblog is a sample REST API in Java that performed CRUD operation on Data stored in a relational database.

I choose to use JavaEE 7 with WildFly application server because it could do the job and that what I know best, I already have WildFly installed on my PC.
I decide to stick with the JavaEE stack (Jax-RS, EJB, Bean Validation) as long as it possible for 2 reasons: 
- The JavaEE stack is heavily tested so I will avoid integration problems
- The JavaEE specs and implementations are provided by the server

## Java and the Development environment
For this project I use [Java 8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) and [NetBeans](https://netbeans.org/downloads/) 8.2 IDE.
The project is a NetBeans Maven Web Application, using Maven embedded in NetBeans. The configuration file of NetBeans is [nb-configuration.xml](https://github.com/Caddarik/theblog/blob/master/nb-configuration.xml) and Maven is configured with the [pom.xml](https://github.com/Caddarik/theblog/blob/master/pom.xml).


## Server
This API run on [WildFly](http://wildfly.org/) 11, a JavaEE 7 Application Server.
The configurations files of the server are in [WEB-INF](https://github.com/Caddarik/theblog/tree/master/src/main/webapp/WEB-INF):
- [jboss-deployment-structure.xml](https://github.com/Caddarik/theblog/blob/master/src/main/webapp/WEB-INF/jboss-deployment-structure.xml) : exclude the WildFly logging module of the deployments because both the application and the server are using SLF4J which could leads to problems
- [jboss-web.xml](https://github.com/Caddarik/theblog/blob/master/src/main/webapp/WEB-INF/jboss-web.xml) and [web.xml
](https://github.com/Caddarik/theblog/blob/master/src/main/webapp/WEB-INF/web.xml) define the context root and a JNDI resource ProjectStage

I folowed the [installation guide](https://docs.jboss.org/author/display/WFLY10/Getting+Started+Guide#GettingStartedGuide-Installation).

I make the SQLite Driver a module of WildFly.
- I create a folder : [WILDFLY_HOME]\modules\system\layers\base\org\sqlite\main
- I copy the jar of the JDBC Driver : sqlite-jdbc-3.21.0.jar in this folder.
- I create a module.xml file in this folder containing: 
    <?xml version="1.0" encoding="UTF-8"?>
    <module xmlns="urn:jboss:module:1.3" name="org.sqlite">

        <resources>
            <resource-root path="sqlite-jdbc-3.21.0.jar"/>
        </resources>
        <dependencies>
            <module name="javax.api"/>
            <module name="javax.transaction.api"/>
            <module name="javax.servlet.api" optional="true"/>
        </dependencies>
    </module>

Then I need to create a Datasource: 
- I add the datasource in the conf file of WildFly (standalone.xml or other) in the `<datasources>` element: 

                <datasource jta="true" jndi-name="java:jboss/datasources/BlogDS" pool-name="BlogDS" enabled="true" use-ccm="false">
                    <connection-url>jdbc:sqlite:D:\sqlitedb\blog.db</connection-url>
                    <driver-class>org.sqlite.JDBC</driver-class>
                    <driver>sqlite</driver>
                    <pool>
                        <min-pool-size>1</min-pool-size>
                        <initial-pool-size>1</initial-pool-size>
                        <max-pool-size>20</max-pool-size>
                    </pool>
                </datasource>

- I add the driver in the conf file of WildFly in the `<drivers>` element: 

                    <driver name="sqlite" module="org.sqlite">
                        <xa-datasource-class>org.sqlite.JDBC</xa-datasource-class>
                    </driver>

- In the conf file of WildFly, in the `<subsystem xmlns="urn:jboss:domain:naming:2.0">` element, I add:

            <bindings>
                <simple name="java:/env/jsf/ProjectStage" value="Development"/>
            </bindings>

This variable must be set to Development for the Development server, SystemTest for the test server and Production for the production server.

## Database
The Data are store in a [SQLite](https://sqlite.org/) 3.21.0 database as required by the exercise.
The scripts to create the database is in  [scripts.sql](https://github.com/Caddarik/theblog/blob/master/src/main/resources/sql/scripts.sql).

I folowed the [installation tutoial](https://www.tutorialspoint.com/sqlite/sqlite_installation.htm).

Step 1 − Go to SQLite download page, and download precompiled binaries from Windows section.

Step 2 − Download sqlite-shell-win32-*.zip and sqlite-dll-win32-*.zip zipped files.

Step 3 − Create a folder C:\>sqlite and unzip above two zipped files in this folder, which will give you sqlite3.def, sqlite3.dll and sqlite3.exe files.

Step 4 − Add C:\>sqlite in your PATH environment variable and finally go to the command prompt and issue sqlite3 command, which should display the following result.


## Logging
I use [SLF4J](https://www.slf4j.org/) / [Logback](https://logback.qos.ch/).
I use the Lombok toolbox so I can use `@Slf4j` annotation on classes for facilitate the logging.
The configuration file of logback in [logback.xml](https://github.com/Caddarik/theblog/blob/master/src/main/resources/logback.xml). This file define a conditional processing to adjust the logging level (TRACE/DEBUG/INFO/WARN/ERROR/FATAL) according to a variable named ProjectStage (Development, UnitTest, SystemTest or Production) so the level of logging adjust automatically.

## Model
The Data are modelized in Java in the package [model](https://github.com/Caddarik/theblog/tree/master/src/main/java/fr/caddarik/theblog/model).
The entities extends [Entity.java](https://github.com/Caddarik/theblog/blob/master/src/main/java/fr/caddarik/theblog/model/Entity.java).
The entities are annotated with [JAXB](https://docs.oracle.com/javase/tutorial/jaxb/intro/index.html) annotation `@XmlRootElement` for XML and JSON binding: [User.java](https://github.com/Caddarik/theblog/blob/master/src/main/java/fr/caddarik/theblog/model/User.java) and [Post.java](https://github.com/Caddarik/theblog/blob/master/src/main/java/fr/caddarik/theblog/model/Post.java).

## Validation
The validation is performed by [Bean Validation](https://docs.oracle.com/javaee/7/tutorial/bean-validation001.htm) / [Hibernate Validator](https://docs.jboss.org/hibernate/validator/5.3/reference/en-US/html_single/).
Class variables are annotated with BeanVal like `@NotNull` or `@Size` but the method of the EJB (DAO, security or service) are also annotated to ensure the validation at each step. In an EJB method, a User or a Post could be annotated with `@Valid` so the whole object is validate.

## DAO
To access the database I first think about JPA but as no implementation (Hibernate, EclipseLink or OpenJPA) support SQLite, I choose [jOOQ](https://www.jooq.org/) Framework to develop the DAO (Data Access Object).
The DAO are in the package [dao](https://github.com/Caddarik/theblog/tree/master/src/main/java/fr/caddarik/theblog/dao).

DAO are `@Stateless` EJB.

jOOQ generated code is in [dao/jooq](https://github.com/Caddarik/theblog/tree/master/src/main/java/fr/caddarik/theblog/dao/jooq).

For the DAO there is: 
- A [DAO.java](https://github.com/Caddarik/theblog/blob/master/src/main/java/fr/caddarik/theblog/dao/DAO.java) interface to define the methods
- An [AbstractDAO.java](https://github.com/Caddarik/theblog/blob/master/src/main/java/fr/caddarik/theblog/dao/AbstractDAO.java) for code factorisation
- [PostDAO.java](https://github.com/Caddarik/theblog/blob/master/src/main/java/fr/caddarik/theblog/dao/PostDAO.java) and [UserDAO.java](https://github.com/Caddarik/theblog/blob/master/src/main/java/fr/caddarik/theblog/dao/UserDAO.java)
- There are mappers to map the entities with the corresponding jOOQ Record : [PostMapper.java](https://github.com/Caddarik/theblog/blob/master/src/main/java/fr/caddarik/theblog/dao/mapper/PostMapper.java) and [UserMapper.java](https://github.com/Caddarik/theblog/blob/master/src/main/java/fr/caddarik/theblog/dao/mapper/UserMapper.java) 
- [DateConverter.java](https://github.com/Caddarik/theblog/blob/master/src/main/java/fr/caddarik/theblog/dao/converter/DateConverter.java) for mapping `java.util.Date` in String because [SQLite store Date in text](http://www.sqlitetutorial.net/sqlite-date/)

For searching into the DB I use a good old SQL query but it could be enhanced by using a search engine such as [ElasticSearch](https://www.elastic.co/fr/products/elasticsearch).

To be able to use JPA/Hibernate to stick with the JavaEE stack, I could change the DB to MySQL, MariaDB or PostgreSQL. If an embedded DB is needed: Apache Derby or H2. As the application deal with XML documents and could easily deal with JSON documents I can use a document DB such as MongoDB (that is also supported by Hibernate).

## Security
I didn't had the time to do this properly and made a homemade solution.
In the package [security](https://github.com/Caddarik/theblog/tree/master/src/main/java/fr/caddarik/theblog/security), the `@Stateless` EJB [AuthorizationChecker.java](https://github.com/Caddarik/theblog/blob/master/src/main/java/fr/caddarik/theblog/security/AuthorizationChecker.java) implements some methods for authorization checking.

The password are passed encrypted to the service with PBKDF2WithHmacSHA1 algorithm, but the encryption is up to the client.

For more security: 
- The services could be encrypted using SSL [configured in WildFly](https://docs.jboss.org/author/pages/viewpage.action?pageId=66322705)
- Use a standard authorization framework like OAuth 2 that RESTEasy implements with [RESTEasy Skeleton Key](http://docs.jboss.org/resteasy/docs/3.0.24.Final/userguide/html_single/index.html#oauth2)

## Services
The REST web services are developed using [Jax-RS](https://docs.oracle.com/javaee/7/tutorial/jaxrs.htm) / [RESTEasy](http://docs.jboss.org/resteasy/docs/3.0.24.Final/userguide/html_single/index.html).
  
They are located in the [service](https://github.com/Caddarik/theblog/tree/master/src/main/java/fr/caddarik/theblog/service) package.

The configuration file of the services is [ApplicationConfig.java](https://github.com/Caddarik/theblog/blob/master/src/main/java/fr/caddarik/theblog/service/ApplicationConfig.java). This file configure the `@ApplicationPath` for the REST service plus register all the services and exception mapper.

Services are EJB annotated with `@Stateless` plus to be REST service the must be annotated with `@Path`. All services are implemented in public method annotated with: 
- `@GET`, `@PUT`, `@DELETE` or `@POST` do define the HTTP verb to use
- an optional `@Path` to precise the path and define `@PathParam` when needed
- ` @Consumes` and/or `@Produces` to define which format will be use for the exchange data. Here I choose to exchange with XML only.

The login and encrypted password are passed in `@HeaderParam`.

The login service is in the [SecurityService.java](https://github.com/Caddarik/theblog/blob/master/src/main/java/fr/caddarik/theblog/service/SecurityService.java). 

All CRUD service on User and Post are respectively in [UserService.java](https://github.com/Caddarik/theblog/blob/master/src/main/java/fr/caddarik/theblog/service/UserService.java) and [PostService.java](https://github.com/Caddarik/theblog/blob/master/src/main/java/fr/caddarik/theblog/service/PostService.java).

## Cache
To implement the cache, I use the [Resteasy Caching Features](http://docs.jboss.org/resteasy/docs/3.0.24.Final/userguide/html_single/index.html#Cache_NoCache_CacheControl) I annotate the service I want to cache with `@Cache(sMaxAge = 5*60)` with the shared cache max age set to 5 minutes.

## Exception
The application Exception are in the [service/exeption](https://github.com/Caddarik/theblog/tree/master/src/main/java/fr/caddarik/theblog/service/exeption) package.

All custom Exception extends [TheBlogException.java](https://github.com/Caddarik/theblog/blob/master/src/main/java/fr/caddarik/theblog/service/exeption/TheBlogException.java). This class defines a `Status status` which correspond to a HTTP Status code and a `String errorCode`.

Jax-RS need Exception mapper located in the [service/exeption/mapper](https://github.com/Caddarik/theblog/tree/master/src/main/java/fr/caddarik/theblog/service/exeption/mapper) package. To map Exception in Response. Mappers should be annotated by `@Provider` and extends `ExceptionMapper`.
I define two mapper: 
- [TheBlogExceptionMapper.java](https://github.com/Caddarik/theblog/blob/master/src/main/java/fr/caddarik/theblog/service/exeption/mapper/TheBlogExceptionMapper.java) that will map the custom Exception extending TheBlogExceptionMapper using the `status` and the `errorCode`
- [ThrowableExceptionMapper.java](https://github.com/Caddarik/theblog/blob/master/src/main/java/fr/caddarik/theblog/service/exeption/mapper/ThrowableExceptionMapper.java) That will map all other exceptions.


## Tests
I perform integration test using JUnit.

The tests are in the package [service](https://github.com/Caddarik/theblog/tree/master/src/test/java/fr/caddarik/theblog/service) of the package test.

All test class are suffixed with IT for Integration Test and extends ServiceIT to factorise some code like the generation of the proxies or the user used for authorisation.

I use [Resteasy Proxy Framework](http://docs.jboss.org/resteasy/docs/3.0.24.Final/userguide/html_single/index.html#d4e2384) to develop a REST client to test my API. This Framework need interfaces to generate the client proxy. Those interface are in the package [service/resource](https://github.com/Caddarik/theblog/tree/master/src/test/java/fr/caddarik/theblog/service/resource). There is an interface for each Service class.

The tests aren't fully automatized, I have to start the server, deploy the application and run test. To fully automatize the tests, I could use the [Arquillian Framework](http://arquillian.org/).

## Documentation
To validate the XML Files I generate XSD form Java classes annotated classes with the [schemagen](https://docs.oracle.com/javase/tutorial/jaxb/intro/j2schema.html) command. I put the XSD in [schema.xsd](https://github.com/Caddarik/theblog/blob/master/src/main/webapp/xsd/schema.xsd) in the webapp folder so client could download it.

There is still the documentation of the REST API to do. So I search a tool that could generate this doc from the JavaDoc and the Jax-RS and JAXB annotations. It seems that [Enunciate](http://enunciate.webcohesion.com/) could do the job but I didn't had the time to try.



