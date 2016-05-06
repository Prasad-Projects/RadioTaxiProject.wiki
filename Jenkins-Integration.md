# Jenkins Setup Instructions Document
This document assumes that you have installed the Jenkins server and it is running at port 9090.

## Configuring Security
The first thing to do is configuring security for Jenkins. Following steps will instruct to set up a
basic level of security around your Jenkins server.

1. Go to "Manage Jenkins" on the dashboard and click on Configure Global security.
2. Check "Enable Security".
3. In the **Access control** options -
    * Check **Jenkins' own user database** option and make sure that _Allow users to sign up is checked_.
    * In the Authorisation section check “Logged in user can do anything” option.
    * Save. Afterwards you will be asked to log in/sign up before managing any Jenkins level or project level settings. For the first time you can sign up. For subsequent times you can even uncheck "Allow users to sign up" option to ensure restricted access.

## Installing Plugins
Jenkins provides many pre-installed plugins however some need to be installed afterwards
according to project requirements. For this project here is a list of plugins that need to be installed.

1. Deploy to container plugin [plugin id: deploy]
2. Git plugin (will also install Git client plugin while installing this) [plugin id: git]
3. Maven integration plugin [plugin id: maven-plugin]
To install these plugins -
1. Go to "Manage Jenkins" on the dashboard and click on "**Manage plugins**"
2. Click on the "available" tab. Search the plugins by the name or id and install. Some may
require restarting server after installation.

## Configuring System
To configure Jenkins globally about Maven and git installation follow these instructions below.

1. Go to "Manage Jenkins" and click on "Configure System".
2. If you want to set any global level you can do so in Global properties.
3. For **git** make sure that Git installation section has following fields already filled -
1. Name: Default
2. Path to executable: git
3. Install automatically is unchecked.
4. In the "**Maven**" section click on "Maven Installation..." button -
1. Click on Add Maven
2. Name: Maven <version> (you can know Maven version by typing `mvn --version` in the terminal)
3. Maven Home: <directory for maven home> (same can be obtained by `mvn --version` command)
4. Install automatically should be unchecked.
5. In "**Jenkins Location**" set the "Jenkins URL" to current URL for dashboard. You can also add sysadmin email id.
6. Save.

## Create Project
Follow these instructions to create a new Maven project to be managed by Jenkins.

1. On the dashboard, click on "New Item".
2. In the "Item name" check "Maven project" option. This will create the project with and will be shown on dashboard.
3. Click on the project. Go to "Configure" option on the left panel.
4. Fill appropriate information about Name and Description.
5. **Source Code Management** -
    1. Check Git.
    2. In the repository URL -
        1. If the repo is local then it would be something like – file:///path/to/dir/with/dot/git/file
        2. Give appropriate user credentials of the user who owns that repo
    3. If the repo is remote (e.g. GitHub repo) then copy the git@.. repo URL (e.g. git@github.com:prasadtalasila/PacketAnalyzer.git) and provide appropriate user credentials.
    4. If you want specific branches to build then you can specify so otherwise you can just leave it black so that Jenkins will check for all the branches present within repo.
6. Build Triggers -
    1. Check “Build whenever a SNAPSHOT dependency is built” and “Poll SCM”.
        1. For Poll SCM option you can schedule polling like a cron job config. (E.g `* * * * *` will poll every minute, `H * * * *` will poll every once in an hour and so on.)
7. Build -
    1. Root POM: <directory where your pom.xml file is located>/pom.xml
8. Post-build Actions -
    1. Click on "Add post-build action" and select "**Deploy war/ear to a container**". (If you don't see this option then you haven't installed **Deploy plugin**. Go back and install it by following instructions specified in **Installing Plugins** section of this document)
    2. In the "WAR/EAR files" section – specify **relative path to war/ear file** with respect to your project root directory (e.g. target/project-SNAPSHOT.war)
    3. Click on "Add a container" and select your container (I am using Tomcat 7.x)
    4. If tomcat is your container then specify **manager user name, manager password and tomcat URL for your server (along with port)**. Note that manager credentials must be of those of _manger-script_ user.
    5. Save.
To build the local workspace you have to build the project. Polling will do it after the interval you
have defined. If you want to build immediately you can click on **Build Now**. For the first time, it
will take some time (downloading Maven dependency packages and so on) but for subsequent times
it must be faster.

## Troubleshooting
1. For any kind of "**Permission Denied**" errors, make sure that you have specified correct user
credentials everywhere. Also make sure that user "jenkins" has access to **all of your project**
**files**.
2. For any container related build errors make sure that your tomcat is **running (not just started)**. For this -
    1. Go to $CATALINA_HOME/bin and run `./shutdown.sh`.
    2. Now run `./catalina.sh run` (not `./catalina.sh start` which will cause the error “Address already in use").
    3. If you ever lock yourself out of Jenkins, go to Jenkins home directory (usually /var/lib/jenkins) and open config.xml file.
        1. Change <userSecurity> tag value to false.
        2. Delete <autorizationStrategy> and <securityRealm> tags.
        3. Restart Jenkins. It will be good as new.