theblog is a sample REST API that performed CRUD operation on Data stored in a relational database

This API run on WildFly 11 JavaEE 7 Application Server.

The Web Services are implemented by using Jax-RS/RESTEasy technologie

The Data are store in a SQLite 3 database as required by the exercie
The scripts to create the database is in  [https://github.com/Caddarik/theblog/blob/master/src/main/resources/scripts.sql]( theblog/src/main/resources/scripts.sql)

The Data are modelized in Java in the package [https://github.com/Caddarik/theblog/tree/master/src/main/java/fr/caddarik/theblog/model](model).
The entities extends Entity
The entities are annotated with JAXB annotation for XML and JSON binding











