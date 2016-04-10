# Tomcat installation

On Ubuntu, you can simply run **sudo apt-get install tomcat7** Note that installing additional packages like tomcat7-docs, tomcat7-admin and tomcat7-examples will give you extra context into running the server.      

# Starting and Running the server

Usually, when installed as per mentioned in the section above, Ubuntu installs tomcat7 packages in two different directories,     
   
1. /usr/share/tomcat7 - This directory has bin folder where all the server running scripts reside (especially the **catalina.sh**. This directory is also known as **CATALINA_HOME**       
2. /var/lib/tomcat7 - This directory has other folders like webapp, server, conf etc. The webapp directory holds the servlet applications running on the server, conf folder has context files (those might also be found in corresponding _classpaths_ in the servelets residing in _webapp_ directory. **THIS DIRECTORY SHOULD BE SET AS CATALINA_BASE**, but in Ubuntu it isn't so.

## Start the server the _service_ way
To start the server you can run the service command -       
** sudo service tomcat7 start ** or restarts (or stop. You got it..)

This will start the server and run the servlets present in webapp directory. Now your goal is to place your war file (say protocolanalyzer.war) in this webapp directory and tomcat will run it on the path **/protocolanalyzer** (That is the default context path specified in [this file](https://github.com/prasadtalasila/PacketAnalyzer/blob/backend/src/main/webapp/META-INF/context.xml))

## Run the _catalina.sh_ script

To start the server -  **./catalina.sh start**       
To start the server and run servlets - **./catalina.sh run**      
To shutdown any previously running tomcat7 instance - **./shutdown.sh**

In Ubuntu where **CATALINA_BASE** is misconfigured (still pointing to _/usr/share/tomcat7/_ directory), running this command directly will break and it will throw a lot of errors saying this and that directory not found and so on. To go around this problem do the following - 

1. Create a file named **setenv.sh** in the /usr/share/tomcat7/bin folder. This is the file where you can specify tomcat level or JVM level environment variables. Remember that you can do so by putting those directly in **catalina.sh** file but doing so is ill-advised (in the catalina.sh file itself! Read it!!)       
2. Put the following line -    
    _CATALINA_BASE="/var/lib/tomcat7/"_     
3. Save the file.      

Now run the catalina.sh script. This time it should work (unless of-course it runs into any _Permission Denied_ problems). And your server is running now.


# Running ProtocolAnalyzer application on Tomcat7

This is a spring application and tomcat treats spring as a servlet. Starting the application means starting the spring servlet which in turn means creating and configuring all its _beanfactories_ and other bean instances (like database client and server beans and so on). If any **single one** of these bean creations fail, the spring servlet won't load and tomcat will not host this application.

Follow these instructions before attempting to run this application on Tomcat7 - 

### Changing tomcat-users.xml file
This file can be found in **conf** directory in CATALINA_BASE directory.

This file should contain manager-gui and manager-script roles and users (along with credentials) to assume these roles. If not already there append the following -    
`
    <user username="admin" password="admin" roles="manager-gui" />          
    <user username="adminscript" password="adminscript" roles="manager-script" />
`

You can change the username and password according to your own liking.

### Setting the setenv.sh file

This file is in $CATALINA_HOME/bin directory. Append the following -      
`
     CATALINA_OPTS="-DPROTOCOL_DATA_FILE=/path/to/PacketAnalyzer/root/dir/data/packet/packet_data.pcap"
`

This is the default pcap data file shipped with the application. You can change this to point to any other pcap file you want to analyze. Just give the correct full path to file.

### Appropriate permissions for Elasticserver data folder

As of now, protocolanalyzer is running a Spring-integrated Elasticsearch server. Hence when the application is being deployed on tomcat, spring tries to create an integrated server. This server tries to create a folder named **data** in the directory from where tomcat7 instance is running (either /var/lib/tomcat7 if you have deployed using service way or /usr/share/tomcat7 if you have run catalina.sh script.)

Have the appropriate write permissions on either of these directories for the elasticsearch server to create its data folder.