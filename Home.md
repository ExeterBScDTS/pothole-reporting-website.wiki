Welcome to the pothole-reporting-website wiki!

# Purpose
A teaching exercise.


# Tools used
* JDK (Java 1.8)
* Maven
* GWT http://www.gwtproject.org/
* Jetty (included in GWT)
* MongoDB (a NoSQL database, switching to another database is trivial)
* Visual Studio Code

# Building the demo

Must install MongoDB as tests require this so Maven won't build package without it.

See https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/ for Ubuntu

Or use Docker. Once Docker is installed on Windows, Mac, or Linux just run -

```
docker run -p 27017:27017 -d mongo:xenial
```


# Getting familiar with the tools

## GWT

http://www.gwtproject.org/doc/latest/tutorial/gettingstarted.html

It isn't intended students become expert in GWT.  If you're already comfortable writing web applications in JavaScript then GWT might not be for you, however it does make it possible to write sophisticated client-server applications in one language.  There are some clever features, for example if the Chrome browser is used for testing the debugger will show the Java source code.

### The UI

http://samples.gwtproject.org/samples/Showcase/Showcase.html#!CwCheckBox

# Getting started

Generate a sample project using the GWT webAppCreator

`webAppCreator -out myApp -junit junit-4.10.jar -templates maven,sample,readme uk.ac.ex.student.bob.myApp`

In VSCode open the myApp folder and examine the files.

To try the application select `package` from the Maven menu.  Once this has completed select `Custom goals...` and enter `gwt:devmode` (this is explained in the readme file).

# Next steps

## Understanding the architecture

The software is going to use a client-server architecture.  The web page being the client and the web server being the server.  Some of you may be more familiar with the terms front-end and back-end.

### Even-driven pattern

https://en.wikipedia.org/wiki/Event-driven_architecture

### Communicating with the server (back-end)

Our server software is going to be implemented in Java as one or more servlets. To communicate between the web-page and the servlet we will use RPC.  See http://www.gwtproject.org/doc/latest/tutorial/RPC.html

Communication in software is almost always explained using diagrams. For example see http://www.gwtproject.org/doc/latest/DevGuideServerCommunication.html

### Asynchronous communication and callbacks
If you've done much Javascript development this should be familiar, but for everyone else there is a bit of a learning curve here.  Don't be surprised if what looks at first to be very simple causes considerable frustration.


# UI design

http://www.gwtproject.org/doc/latest/DevGuideUiPanels.html

http://www.gwtproject.org/doc/latest/DevGuideUiCustomWidgets.html

# Testing and debugging

## Using gwt:devmode

### Front-end (web page) changes

Refresh the browser.  Changes to assets in ```webapp->WEB-INFO``` such as ```myApp.html``` will not be seen.  To update these quit the development mode server and re-build the ```package``` using Maven.  

### Back-end (servlet) changes

Click the '''Restart Server''' button 

# Extending with libraries

OOP makes reusing code much easier and safer (fewer surprises and errors). So let's see how we might add a more sophisticated component to our UI. For example an interactive map that allows us to find a location and select a point.  

## Maps

See https://github.com/geosdi/GWT-OpenLayers 
Unfortunately some parts of the tutorial are out of date.
For the showcase examples http://demo.gwtopenlayers.org/gwt_ol_showcase/GwtOpenLayersShowcase.html

For API docs http://www.gwtopenlayers.org/apidocs/

See https://mvnrepository.com/artifact/org.gwtopenmaps.openlayers/gwt-openlayers-client for available versions.


How to http://www.gwtopenlayers.org/user-reference.html
 

https://github.com/branflake2267/GWT-Maps-V3-Api
https://groups.google.com/forum/#!topic/google-web-toolkit/XNqlzgDhMJ0

## Jetty (or Tomcat) web server

### Authentication

www.eclipse.org/jetty/documentation/9.3.x/configuring-security-authentication.html

The Jetty test servlet includes a logon example See https://github.com/eclipse/jetty.project/blob/jetty-9.3.x/tests/test-webapps/test-jetty-webapp/src/main/webapp/logon.html  you'll also need to copy the corresponding Java servlet code.


# Alternatives
There really are too many to even start to list them, let alone discuss their various merits.  It is worth saying that most websites are not built using Java, but Java is widely used by large enterprises such as banks and retailers.

