This page will help you quickly get up and running with [Sesame Server](http://rdf4j.org/doc/using-sesame), the RDF database server that's part of the [Sesame](http://rdf4j.org/) a Java RDF framework.

# Install Apache Tomcat 8 (or later)

Make sure the latest version of Java is installed. You can download it from the (Java Standard Edition download page)[http://www.oracle.com/technetwork/java/javase/downloads/index.html].

Download the Apache Tomcat 8 installation from the [Tomcat download page](http://tomcat.apache.org/download-80.cgi)
* For Windows, download the 32-bit or 64-bit Windows ZIP and run the installer
* For Unix or Mac, download the tar.gz and extract into a folder

Add a user for the Tomcat manager. Edit `(installation folder)/conf/tomcat-users.xml` and add the following lines:

      <role rolename="manager-gui"/>
      <user username="YOUR_USERNAME" password="YOUR_PASSWORD" roles="manager-gui"/>

Replace YOUR_USERNAME and YOUR_PASSWORD with a username and password to use. The password can be blank.

Tomcat runs on port 8080 by default. If you want to change it, edit `(installation folder)/conf/server.xml` and change the port.

# Download and extract Sesame

Open the (Sesame download page)[http://sourceforge.net/projects/sesame/files/Sesame%202/] and download the latest version of the Sesame SDK. It will be a tar.gz file. Extract it into a folder.

# Start Tomcat

Start Tomcat:
* For Windows, run the Tomcat manager (tomcat8w.exe) and click the Start button.
* For Unix or Mac, run `(installation folder)/bin/startup.sh`

If you didn't change the port, Tomcat should now be running on http://localhost:8080

# Deploy the Sesame web applications

Go to the Tomcat page - http://localhost:8080 unless you changed the port - and click the "Manager App" button. You will be prompted for the username and password that you added to tomcat-users.xml. This will bring up the app manager page.

Find the **Deploy** section of the app manager page and click the button to select a WAR file to upload. Navigate to the folder where you extracted the Sesame SDK. It has a `war/` folder that contains two files. Choose `openrdf-sesame.war` to deploy the Sesame server. Then repeat the process to deploy `openrdf-workbench.war`.

The Sesame workbench should now be running: http://localhost:8080/openrdf-workbench

# Create an RDF database

Go to the (Sesame workbench)[http://localhost:8080/openrdf-workbench] and click "New repository" to create a repository. The pbprdf repositories are small enough to fit into an In Memory Store. Enter an ID (like "MyRdfDatabase"), click Next, and click Next again.

Your RDF database is now created.
