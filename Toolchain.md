#Tools required for the project

##Server Side

* Java 8
    * http://serverfault.com/questions/664643/how-can-i-upgrade-to-java-1-8-on-an-amazon-linux-server

* [Eclipse](http://www.eclipse.org/downloads/)
    * [M2Eclipse](http://www.eclipse.org/m2e/) - Apache Maven plugin for Eclipse

* [Apache Maven](http://maven.apache.org/download.cgi)
    * [Installation](http://maven.apache.org/install.html)
    * [Maven Model] (http://maven.apache.org/ref/3.3.9/maven-model/maven.html)

* Apache Tomcat
    * http://in4ray.blogspot.in/2012/04/install-tomcat-7-on-amazon-linux.html
    * https://help.ubuntu.com/lts/serverguide/tomcat.html
    * http://www.mkyong.com/tomcat/tomcat-default-administrator-password/
    * https://www.mulesoft.com/tcat/understanding-apache-tomcat

* Amazon AWS EC2
    * Set up Amazon AWS EC2 instance (free tier) for hosting the application. Useful links on setting up an instance -
        * http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html
        * http://docs.aws.amazon.com/awsconsolehelpdocs/latest/gsg/getting-started.html
        * http://docs.aws.amazon.com/gettingstarted/latest/wah-linux/getting-started-application-server.html
        * http://docs.aws.amazon.com/AWSEC2/latest/CommandLineReference/Welcome.html
        * http://docs.aws.amazon.com/cli/latest/reference/ec2/index.html
    * [Tips for Securing EC2 Instance](http://developer.amazonwebservices.com/connect/entry.jspa?externalID=1233)

* Jenkins
    * [RedHat Repository for Jenkins](http://pkg.jenkins-ci.org/redhat/)
    * [Setting up a Jenkins build server on EC2](http://markunsworth.com/2012/02/11/setting-up-a-jenkins-build-server-on-ec2/)
    * [Github OAuth Plugin](https://wiki.jenkins-ci.org/display/JENKINS/Github+OAuth+Plugin)
    * [GitHub Plugin](https://wiki.jenkins-ci.org/display/JENKINS/GitHub+Plugin)
    * [Embeddable Build Status Plugin](https://wiki.jenkins-ci.org/display/JENKINS/Embeddable+Build+Status+Plugin)

* Apache Cassandra
    * Installation instructions -
        * http://docs.datastax.com/en/cassandra/3.x/cassandra/install/installRHEL.html
        * https://www.digitalocean.com/community/tutorials/how-to-install-cassandra-and-run-a-single-node-cluster-on-a-ubuntu-vps
        * http://wiki.apache.org/cassandra/GettingStarted
    * [Starting and Stopping Cassandra](https://docs.datastax.com/en/cassandra/2.0/cassandra/reference/referenceStartStopTOC.html)
    * [cassandra.yaml configuration file](https://docs.datastax.com/en/cassandra/1.2/cassandra/configuration/configCassandra_yaml_r.html)

* JUnit4 + EasyMock
    * [JUnit Maven repository] (http://mvnrepository.com/artifact/junit/junit)
    * http://stackoverflow.com/questions/15029634/maven-doesnt-find-org-junit-even-though-its-in-the-dependencies

* JBehave

##Client Side

* [Materialize](http://materializecss.com/) CSS framework

* Backbone.js

* Google Maps JavaScript API
    * [Documentation](https://developers.google.com/maps/documentation/javascript/)