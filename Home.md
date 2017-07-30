This is the home page for "jackson-module-hibernate" project (although more correctly it should be "jackson-datatype-hibernate"; naming difference is for historical reasons).
Module supports datatypes of Hibernate versions 3.x and 4.x; as well as some of associated behavior such as lazy-loading and detection of transiency (`@Transient` annotation).

Unlike with most projects, there are actually two artifacts: one to use with Hibernate 3.x, and the other with Hibernate 4.x.

The main deliverables of the project are jars that contains extension to [Jackson](../../../jackson)
data processing library, to extend it so that it can convert between Hibernate POJOs and JSON (and other supported data formats, such as [XML](../../../jackson-dataformat-xml)).

## License

Project is licensed under Apache License 2.0 (http://www.apache.org/licenses/LICENSE-2.0.txt)

## Documentation

### Javadocs

* 2.9
    * [Hibernate3](http://FasterXML.github.com/jackson-datatype-hibernate/javadoc/h3/2.9/) / [Hibernate4](http://FasterXML.github.com/jackson-datatype-hibernate/javadoc/h4/2.9/) / [Hibernate5](http://FasterXML.github.com/jackson-datatype-hibernate/javadoc/h5/2.9)
* 2.8
    * [Hibernate3](http://FasterXML.github.com/jackson-datatype-hibernate/javadoc/h3/2.8/) / [Hibernate4](http://FasterXML.github.com/jackson-datatype-hibernate/javadoc/h4/2.8/) / [Hibernate5](http://FasterXML.github.com/jackson-datatype-hibernate/javadoc/h5/2.8)
* 2.4
    * [[Hibernate3 | http://FasterXML.github.com/jackson-datatype-hibernate/javadoc/h3-2.4/]] / [[Hibernate4 | http://FasterXML.github.com/jackson-datatype-hibernate/javadoc/h4-2.4/]]
* 2.3
    * [[Hibernate3 | http://FasterXML.github.com/jackson-datatype-hibernate/javadoc/h3-2.3.0/]] / [[Hibernate4 | http://FasterXML.github.com/jackson-datatype-hibernate/javadoc/h4-2.3.0/]]
* 2.2
    * [[Hibernate3 | http://FasterXML.github.com/jackson-datatype-hibernate/javadoc/h3-2.2.0/]] / [[Hibernate4 | http://FasterXML.github.com/jackson-datatype-hibernate/javadoc/h4-2.2.0/]]
* 2.1
    * [[Hibernate3 | http://FasterXML.github.com/jackson-datatype-hibernate/javadoc/h3-2.1.0/]] / [[Hibernate4 | http://FasterXML.github.com/jackson-datatype-hibernate/javadoc/h4-2.1.0/]]
* 2.0
    * [[Hibernate3 | http://FasterXML.github.com/jackson-datatype-hibernate/javadoc/h3-2.0.5/]] / [[Hibernate4 | http://FasterXML.github.com/jackson-datatype-hibernate/javadoc/h4-2.0.5/]]

## Downloads

Note: only needed if using a build system that requires local jars; otherwise you can just use Maven repository.

* 2.4.1 (17-Jun-2014)
    * [[Hibernate3 | http://repo2.maven.org/maven2/com/fasterxml/jackson/datatype/jackson-datatype-hibernate3/2.4.1/jackson-datatype-hibernate3-2.4.1.jar]] /  [[Hibernate4 | http://repo2.maven.org/maven2/com/fasterxml/jackson/datatype/jackson-datatype-hibernate4/2.4.1/jackson-datatype-hibernate4-2.4.1.jar]]
* 2.3.4 (17-Jul-2014)
    * [[Hibernate3 | http://repo2.maven.org/maven2/com/fasterxml/jackson/datatype/jackson-datatype-hibernate3/2.3.4/jackson-datatype-hibernate3-2.3.4.jar]] /  [[Hibernate4 | http://repo2.maven.org/maven2/com/fasterxml/jackson/datatype/jackson-datatype-hibernate4/2.3.4/jackson-datatype-hibernate4-2.3.4.jar]]
* 2.2.3 (23-Aug-2013)
    * [[Hibernate3 | http://repo2.maven.org/maven2/com/fasterxml/jackson/datatype/jackson-datatype-hibernate3/2.2.3/jackson-datatype-hibernate3-2.2.3.jar]] /  [[Hibernate4 | http://repo2.maven.org/maven2/com/fasterxml/jackson/datatype/jackson-datatype-hibernate4/2.2.3/jackson-datatype-hibernate4-2.2.3.jar]]
* 2.1.2 (08-Dec-2012)
    * [[Hibernate3 | http://repo2.maven.org/maven2/com/fasterxml/jackson/datatype/jackson-datatype-hibernate3/2.1.2/jackson-datatype-hibernate3-2.1.2.jar]] / [[Hibernate4 | http://repo2.maven.org/maven2/com/fasterxml/jackson/datatype/jackson-datatype-hibernate4/2.1.2/jackson-datatype-hibernate4-2.1.2.jar]]
* 2.0.5
    * [[Hibernate3 | http://repo2.maven.org/maven2/com/fasterxml/jackson/datatype/jackson-datatype-hibernate3/2.0.5/jackson-datatype-hibernate3-2.0.5.jar]] / [[Hibernate4 | http://repo2.maven.org/maven2/com/fasterxml/jackson/datatype/jackson-datatype-hibernate4/2.0.5/jackson-datatype-hibernate4-2.0.5.jar]]
