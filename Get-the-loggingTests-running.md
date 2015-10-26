For the test you need a local installation of ActiveMQ. Get a copy from http://activemq.apache.org/download.html and unpack ActiveMQ. Then open a command line window at the root folder (should be something like "c:\Tools\apache-activemq-5.12.0") and start the service with the command:

    bin\activemq start

Test the running activeMQ service with a web browser, by opening the page http://localhost:8161 (Login/Passw: admin/admin). You need to login to see the menu with links to topics, subscribers, etc. 

Then use the git clone command for the LoggingTests and open a command line window at the root folder. You need to create the eclipse project with the command:

    gradlew eclipse

Import the new eclipse projects into your eclipse workspace (Import...Existing Projects into Workspace). You may now start the two projects with the "run as application" within eclipse. The two projects may also be compiled and started with "gradlew run" (however, the print output of the two processes will then be written into the console output).

* DummyLogSource just creates a error log messages in endless loop into a JMS-Topic. 
* LogSink subrcribes to that topic. 


