# Home: Jackson support for Hibernate3/4 datatypes

This is the home page for "jackson-module-hibernate" project (although more correctly it should be "jackson-datatype-hibernate"; naming difference is for historical reasons).

Unlike with most projects, there are actually two artifacts: one to use with Hibernate 3.x, and the other with Hibernate 4.x.

The main deliverables of the project are jars that contains extension to [[Jackson | http://wiki.fasterxml.com/JacksonHome]] JSON library, to extend it so that it can convert between Hibernate POJOs and JSON.

## Documentation:

Javadocs:

* Hibernate3 module [[2.0.x | http://FasterXML.github.com/jackson-module-hibernate/javadoc/h3-2.0.5/]]
* Hibernate4 module [[2.0.x | http://FasterXML.github.com/jackson-module-hibernate/javadoc/h4-2.0.5/]]

## Downloads:

Note: only needed if using a build system that requires local jars; otherwise you can just use Maven repository.

* Hibernate3 module, 2.0.5: [[jar | http://repo2.maven.org/maven2/com/fasterxml/jackson/datatype/jackson-datatype-hibernate3/2.0.5/jackson-datatype-hibernate3-2.0.5.jar]]
* Hibernate4 module, 2.0.5: [[jar | http://repo2.maven.org/maven2/com/fasterxml/jackson/datatype/jackson-datatype-hibernate4/2.0.5/jackson-datatype-hibernate4-2.0.5.jar]]
