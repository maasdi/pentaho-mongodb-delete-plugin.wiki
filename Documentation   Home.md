# Pentaho MongoDB Delete Plugin

The Kettle Plugin to provides kettle steps for delete document inside a Mongo DB collection.

Building
---------

The Pentaho MongoDB Delete Plugin is built with Apache Maven for dependency management. To build from source code.

$ git clone git://github.com/maasdi/pentaho-mongodb-delete-plugin.git
$ cd pentaho-mongodb-delete-plugin
$ mvn package
Maven will compile and package all you need and will create new folder 'pentaho-mongodb-delete-plugin' under target directory.

Intallation
------------

1. Download binary here then extract the zip file OR If you build from source code go to folder target/pentaho-mongodb-delete-plugin
2. Copy folder pentaho-mongodb-delete-plugin and all contents
3. Paste to folder ${KETTLE/PDI INSTALATION DIRECTORY}/plugins/steps
4. If your PDI still running, please restart and you should see new steps MongoDB Delete under Big Data category
![MongoDB Delete](https://raw.githubusercontent.com/maasdi/pentaho-mongodb-delete-plugin/master/MongDB%20Delete.png)

License
-----------
Licensed under the Apache License, Version 2.0.