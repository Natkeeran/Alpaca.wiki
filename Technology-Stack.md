Alpaca contains several OSGI modules or bundles.  They are grouped together as features and deployed to Karaf container.

## [OSGi](https://www.osgi.org/developer/architecture/)
OSGi is a specification to develop and deploy modular Java applications.  It allows for dynamic deployment (hot deployment) and dependency management. 

The base unit of resources is called a bundle.  Bundle is similar to a jar file, with additional information to be processed as an OSGi component.  Several bundles can be grouped together into a Feature and installed together.  OSGi bundles can be run on containers implementing the OSGi specification.  Apache Karaf one such container

## [Karaf](https://karaf.apache.org/manual/latest/overview.html)
Apache Karaf is a container that can be used to deploy an array of applications such servlets, apache camel components, jars etc. 

### Karaf - Bundle - Hello World 
Download a bundle to the vagrant.  An example hello world bundle is here: https://github.com/moghaddam/developmentor/blob/master/helloworld/target/helloworld-1.0.0.jar

In Islandora CLAW vagrant, you can login to Karaf using ssh.  The password is karaf.  Note that you can use linux commands such as grep in addition to Karaf commands.  

```
ssh -p 8101 karaf@localhost
```

Install the bundle:
```
karaf@root()> bundle
karaf@root(bundle)> install file:///home/helloworld2-1.0.0.jar
Bundle ID: 242
```

The installation will return a bundle id.  You can issue the list command to verify that bundle is on the list.  Initially it will have *Installed* status.

As per OSGi specification, before a bundle can be started, it has to be Resolved.  To resolve, issue the following command.  
```
karaf@root(bundle)> resolve 242
```

You can start and stop the bundle as below.
```
karaf@root(bundle)> start 242
Hello World!
karaf@root(bundle)> stop 242
Goodbye World!
karaf@root(bundle)> 
```

### Karaf - Features - Hello World 
Karaf Features allows for bundles to be grouped, managed and deployed together.  Features can be nested as well.  Feature files of frameworks such as Apache Camel or Apache ActiveMQ can be used to deploy those services.  

A simple Features file is as below.  

```
<features>
  <feature name='greeter_server' version='1.0'>
    <bundle>file:///home/helloworld-1.0.0.jar</bundle>
    <bundle>file:///home/helloworld2-1.0.0.jar</bundle>
  </feature>
</features>
```

You can add the features to Karaf as below:
```
karaf@root()> feature:repo-add file:///home/features.xml
```
You can install the feature's bundles as below.  

```
karaf@root(feature)> install greeter_server
Hello World 2 !
Hello World!
```

Uninstalling the feature.
```
karaf@root(feature)> uninstall greeter_server
Goodbye World 2 !
Goodbye World!

```

## [Gradle](https://docs.gradle.org/current/userguide/tutorial_using_tasks.html)
Gradle is used by Alpaca as a build and package management tool.  It is similar to Maven.  


## [Apache Camel](http://camel.apache.org/book-getting-started.html)
Apache Camel is an integration framework that aids in implementing integration patterns.  

### Running Apache Camel Routes as OSGi
Maven has camel-archetype-blueprint which can be used to create apache-camel OSGi bundle project structure.  

```
mvn archetype:generate -DarchetypeGroupId=org.apache.camel.archetypes -DarchetypeArtifactId=camel-archetype-blueprint -DarchetypeVersion=2.9.0 -DarchetypeRepository=https://repository.apache.org/content/groups/snapshots-g
```

## [Apache ActiveMQ](http://activemq.apache.org/getting-started.html)

## References
* [OSGI for Beginners](http://www.theserverside.com/news/1363825/OSGi-for-Beginners)
* [Playing with Apache Karaf Console](http://www.javaindeed.com/playing-with-apache-karaf-console/)
* [Karaf Quick Start](https://karaf.apache.org/manual/latest/quick-start.html)
* [ActiveMQ Introduction](http://tech.lalitbhatt.net/2014/08/activemq-introduction.html)
