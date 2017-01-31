Alpaca contains several OSGI modules or bundles.  They are grouped together as features and deployed to Karaf container.

## [OSGi](https://en.wikipedia.org/wiki/OSGi)
OSGi is a specification to develop and deploy modular Java applications.  It allows for dynamic deployment (hot deployment) and dependency management. 

The base unit of resources is called a bundle.  Bundle is similar to a jar file, with additional information to be processed as an OSGi component.  Several bundles can be grouped together into a Feature and installed together.  OSGi bundles can be run on containers implementing the OSGi specification.  Apache Karaf one such container

## [Karaf](https://karaf.apache.org/manual/latest/overview.html)
Apache Karaf is a container that can be used to deploy an array of applications such servlets, apache camel components, jars etc. 

### Karaf - Hello World Bundle
Download a bundle to the vagrant.  An example hello world bundle is here: https://github.com/moghaddam/developmentor/blob/master/helloworld/target/helloworld-1.0.0.jar

In Islandora CLAW vagrant, you can login to Karaf using ssh.  The password is karaf.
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

### Karaf - Hello World Features



## References
* [OSGI for Beginners](http://www.theserverside.com/news/1363825/OSGi-for-Beginners)
