#Tools required for the project

##Server Side

* Java 8
    * [Install Java 8 in Ubuntu](http://www.webupd8.org/2014/03/how-to-install-oracle-java-8-in-debian.html)
    * [Install Java 8 on Amazon AWS](http://serverfault.com/questions/664643/how-can-i-upgrade-to-java-1-8-on-an-amazon-linux-server)

* [Eclipse](http://www.eclipse.org/)
    * [Download](http://www.eclipse.org/downloads/)

* [Apache Maven](http://maven.apache.org/download.cgi)
    * [Installation](http://maven.apache.org/install.html)
    * [M2Eclipse - Apache Maven plugin for Eclipse](http://www.eclipse.org/m2e/)
        * [Installation instructions](https://github.com/Akamoha/OOP-Resources#6-maven)

* [Apache Tomcat](http://tomcat.apache.org/)
    * [Tomcat as a service installation and configuration on Ubuntu](https://help.ubuntu.com/lts/serverguide/tomcat.html)
    * [Tomcat as a stand-alone process installation on Linux] (https://www.mulesoft.com/tcat/tomcat-linux)
    * [Tomcat installation on Amazon AWS](http://in4ray.blogspot.in/2012/04/install-tomcat-7-on-amazon-linux.html)
    * [Set default administrator password for Tomcat Manager](http://www.mkyong.com/tomcat/tomcat-default-administrator-password/)

* [Git](https://git-scm.com/downloads)
    * [Download and install on Linux](https://git-scm.com/download/linux)
    * [Set Up Git](https://help.github.com/articles/set-up-git/#platform-linux)
    * [Docs](https://git-scm.com/docs/) - See sections "Basic Snapshotting", "Branching and Merging", "Sharing and Updating Projects", `log`, `diff`
    * Useful commands -
        * [Copy commits from one branch to another](http://stackoverflow.com/questions/2474353/how-to-copy-commits-from-one-branch-to-another)
        * [Undo uncommitted changes](http://stackoverflow.com/questions/14075581/git-undo-all-uncommitted-changes)
        * [Edit an incorrect commit message](http://stackoverflow.com/questions/179123/edit-an-incorrect-commit-message-in-git)
        * [See diff between current state and last commit](http://stackoverflow.com/questions/17244471/see-diff-between-current-state-and-last-commit)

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

* [Apache Cassandra](http://cassandra.apache.org/)
    * NOTE - Download the tick-tock
    * Installation instructions -
        * [As a stand-alone process](https://www.digitalocean.com/community/tutorials/how-to-install-cassandra-and-run-a-single-node-cluster-on-a-ubuntu-vps)
        * [As a service on Debian-based systems (Ubuntu, Linux Mint, etc.)](http://docs.datastax.com/en/cassandra/3.x/cassandra/install/installDeb.html)
        * [As a service on RHEL-based systems (Red Hat, Fedora, etc.)](http://docs.datastax.com/en/cassandra/3.x/cassandra/install/installRHEL.html)
        * [Getting Started](http://wiki.apache.org/cassandra/GettingStarted)
    * [What ports does Cassandra use?](https://wiki.apache.org/cassandra/FAQ#ports) - Some of these ports are configurable via _$CASSANDRA_HOME/conf/cassandra.yaml_ file.
    * [Starting and Stopping Cassandra](https://docs.datastax.com/en/cassandra/2.1/cassandra/reference/referenceStartStopTOC.html)
    * [Starting and Stopping Cassandra on Windows](https://docs.datastax.com/en/cassandra_win/3.0/cassandra/initialize/referenceStartStopWin.html)
    * [cassandra.yaml configuration file](https://docs.datastax.com/en/cassandra/1.2/cassandra/configuration/configCassandra_yaml_r.html)
    * [DataStax Java Driver For Apache Cassandra](http://mvnrepository.com/artifact/com.datastax.cassandra/cassandra-driver-core/3.0.0) - Include this in your _pom.xml_ file.
        * [Java driver dependencies](http://docs.datastax.com/en/latest-java-driver/java-driver/reference/settingUpJavaProgEnv_r.html) - Search for listed dependencies on http://mvnrepository.com/ and add them to _pom.xml_
    * [Uninstalling Cassandra](http://docs.datastax.com/en/cassandra/3.x/cassandra/install/installRemove.html)

* JUnit4 + EasyMock
    * [JUnit Maven repository] (http://mvnrepository.com/artifact/junit/junit)
    * http://stackoverflow.com/questions/15029634/maven-doesnt-find-org-junit-even-though-its-in-the-dependencies

* JBehave

##Client Side

* [Materialize](http://materializecss.com/) CSS framework

* Backbone.js

* Google Maps JavaScript API
    * [Documentation](https://developers.google.com/maps/documentation/javascript/)