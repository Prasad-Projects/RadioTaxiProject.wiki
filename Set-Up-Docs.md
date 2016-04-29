#Installing java
* check if Java is not already installed using `java -version`. If it returns "The program java can be found in the following packages", Java hasn't been installed yet.
* Execute the following command to install java(oracle java 8):   
`sudo add-apt-repository ppa:webupd8team/java`   
`sudo apt-get update`   
`sudo apt-get install oracle-java8-installer`  

* Setting Java environment variables:
To automatically set up the Java 8 environment variables, you can install the following package: `sudo apt-get install oracle-java8-set-default`

#Setting up Eclipse
* Download Eclipse IDE for Java EE Developers, since it already contains most of the plugins required for web development. [Download link](http://www.eclipse.org/downloads/)

#Configuring Apache Tomcat in Eclipse
* If you do not have Apache Tomcat on your machine, you will first need to download and unzip Apache Tomcat.
[Download link](http://jakarta.apache.org/tomcat/)
* Open Eclipse Environment and make sure that you are in Java EE perspective.
* Click on Servers Tab
* Click on No servers are available. Click this link to create a new server...
* Click Tomcat v8.0 Server and Next
![](http://cdn3.crunchify.com/wp-content/uploads/2015/01/Add-tomcat-server-8-to-Eclipse.png)
* Select Apache installation Directory and click Finish. 
![](http://cdn3.crunchify.com/wp-content/uploads/2015/01/Eclipse-New-Server-Addition-Dialogue.png)
* Now right click on Server and click Start. 
![](http://cdn.crunchify.com/wp-content/uploads/2015/01/Start-Tomcat-in-Eclipse-Environment.png)
* It should be up and running on port 8080 and you could visit default page using URL: http://localhost:8080/

#Using Apache Tomcat from terminal as standalone service
* Create a separate, non-root user account set up on your server. Do this by completing steps 1-4 in the [initial server setup](https://www.digitalocean.com/community/tutorials/how-to-install-apache-tomcat-7-on-ubuntu-14-04-via-apt-get) for Ubuntu. We will use the demo user created here for the rest of this tutorial.
* Update your apt-get package lists:  
`sudo apt-get update`
* Run the following command to start the installation:  
`sudo apt-get install tomcat7`  
Answer yes at the prompt to install tomcat. This will install Tomcat and its dependencies, such as Java, and it will also create the tomcat7 user. It also starts Tomcat with its default settings.
* Open the Tomcat7 parameters file:  
`sudo nano /etc/default/tomcat7`
Find the JAVA_OPTS line and replace it with the following. Feel free to change the Xmx and MaxPermSize values—these settings affect how much memory Tomcat will use:  
`JAVA_OPTS="-Djava.security.egd=file:/dev/./urandom -Djava.awt.headless=true -Xmx512m -XX:MaxPermSize=256m -XX:+UseConcMarkSweepGC"`  
Save and exit.
* Restart Tomcat with this command:
`sudo service tomcat7 restart`
* In order to use the manager webapp add a login to Tomcat server. Do this by editing the tomcat-users.xml file:  
`sudo nano /etc/tomcat7/tomcat-users.xml`
Add a user who can access the manager-gui and admin-gui. Do so by defining a user similar to the example below. Be sure to change the username and password to something secure:
`<tomcat-users>`    
`    <user username="admin" password="password" roles="manager-gui,admin-gui"/>`  
`</tomcat-users>`  
* Save and quit the tomcat-users.xml file. To put our changes into effect, restart the Tomcat service:  
`sudo service tomcat7 restart`  
* Now that we've configured an admin user, let's access the web management interface in a web browser:  
Open in web browser:
`http://server_IP_address:8080` (generally server_IP_address is localhost)
You will see something like the following image:  
![](https://assets.digitalocean.com/blog/Tomcat7_Ubuntu14/3.png)
* Let's take a look at the Web Application Manager, accessible via the link or `http://server_IP_address:8080/manager`  
![](https://assets.digitalocean.com/blog/Tomcat7_Ubuntu14/1.png)
* Your installation of Tomcat is complete! Your are now free to deploy your own webapps!

# Install Maven into Eclipse as Embed Program
* Go to help and click on Install New Software   
![](http://o7planning.org/web/fe/default/en/document/5189/image-provider?type=i&imageId=5317)
* Click on Add and enter:   
Name: m2e   
Location: http://download.eclipse.org/technology/m2e/releases
* Select Maven Installation for Eclipse and install it
![](http://o7planning.org/web/fe/default/en/document/5189/image-provider?type=i&imageId=1060028)

#Installing Maven in Ubuntu
* Run command `sudo apt-get install maven` , to install the latest Apache Maven.
* Run command `mvn -version` to verify your installation.
* You can build your project by executing the command `mvn clean package` inside your project directory.

#Installing and setting up Jenkins
##Installing Jenkins
* Before we can install Jenkins, we have to add the key and source list to apt. This is done in 2 steps, first we'll add the key.  
`wget -q -O - http://pkg.jenkins-ci.org/debian/jenkins-ci.org.key | apt-key add -`  
Secondly, we'll create a sources list for Jenkins.  
`echo deb http://pkg.jenkins-ci.org/debian binary/ > /etc/apt/sources.list.d/jenkins.list`  
Now, we only have to update apt's cache before we can install Jenkins.  
`apt-get update`  
As the cache has been updated we can proceed installing Jenkins. Note that Jenkins has a big bunch of dependencies, so it might take a few moments to install them all.  
`apt-get install jenkins`  
* Now that you have Jenkins installed on your system, you are in a good position to run Jenkins, but, after a few modifications. Go to http://localhost:8080/jenkins. You need some more configurations.
Copy the jenkins.war file that you would have recieved after downloading Jenkins. Now you may wander, where is it. Run the whereis command to find where it is  
![](https://seleniumwithjavapython.files.wordpress.com/2015/06/workspace-1_031.png?w=697&h=393)
* We find that it is in /usr/share/jenkins. It’s time to go to the corresponding folder and then locate the file.  
![](https://seleniumwithjavapython.files.wordpress.com/2015/06/workspace-1_032.png?w=706&h=397)
* Now we need to copy this file to /var/lib/tomcat7/webapps. But there is a catch-
Ubuntu doesn’t allows simply copy pasting of any files or folders in this case, because these are system program files. So you need to have a workaround. We will use the gksudo command to get superuser access and then copy paste the files.  
Now gksudo doesn’t comes pre-installed with Linux. So we go ahead and install it too. It is a very light file (~700 KBs).  
Once we have it installed, we go ahead and run this command  
`gksudo nautilus`
* We copy the jenkins.war file from /usr/share/jenkins  to  /var/lib/tomcat7/webapps.
You’ll see a jenkins folder immediately gets created
* To change the home directory, use JENKINS_HOME environment variable or set the JENKINS_HOME system property. See Container-specific documentation for more details of how to do this.
Now you will need to run these three commands
`cd /usr/share/tomcat7`  
`sudo mkdir .jenkins`  
`sudo chown tomcat7:nogroup .jenkins`  
* Re-start your tomcat7 server with this command  
`sudo service tomcat7 restart`
* Once tomcat7 restarts, go ahead and type this in browser `http://localhost:8080/jenkins`. You will see Jenkins start up. It will take some time at first
![](https://seleniumwithjavapython.files.wordpress.com/2015/06/workspace-1_039.png?w=661&h=373)

* For detailed tutorials on jenkins use [this](https://seleniumwithjavapython.wordpress.com/home/jenkins-installation/) link.

# Using Git (a source code management (SCM) system)
* Run the command `sudo apt-get install git-all` to install the latest Git.
* To reate a new directory, open it and perform a `git init` to create a new git repository.
* To create a working copy of a local repository , execute the command `git clone /path/to/repository`, when using a remote server, your command will be `git clone username@host:/path/to/repository`
* To propose changes (add it to the Index) use, `git add <filename>` or `git add *` (to add all files).
* This is the first step in the basic git workflow. 
* To actually commit these changes use `git commit -m "Commit message"`
* Now the file is committed to the HEAD, but not in your remote repository yet.
* Your changes are now in the HEAD of your local working copy. To send those changes to your remote repository, execute `git push origin master`. (Change master to whatever branch you want to push your changes to. )
* If you have not cloned an existing repository and want to connect your repository to a remote server, you need to add it with `git remote add origin <server>`.

##Branching
* Branches are used to develop features isolated from each other. The master branch is the "default" branch when you create a repository. Use other branches for development and merge them back to the master branch upon completion.
* Create a new branch named "feature_x" and switch to it using `git checkout -b feature_x`.
* To switch back to master use `git checkout master`
* TO delete the branch again use `git branch -d feature_x`.
* A branch is not available to others unless you push the branch to your remote repository using `git push origin <branch>`.

###Update & Merge
* To update your local repository to the newest commit, execute `git pull` in your working directory to fetch and merge remote changes.
* To merge another branch into your active branch (e.g. master), use `git merge <branch>`. In both cases git tries to auto-merge changes. Unfortunately, this is not always possible and results in conflicts. You are responsible to merge those conflicts manually by editing the files shown by git. After changing, you need to mark them as merged with `git add <filename>` before merging changes, you can also preview them by using
`git diff <source_branch> <target_branch>`.

* For detailed tutorials on using git use [this](http://rogerdudler.github.io/git-guide/) link.