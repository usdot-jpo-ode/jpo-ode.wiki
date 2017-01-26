# Procedure to use new logging functionality
##Steps to turn on/off logging during application runtime.
1. Start ode, Kafka, and Zookeeper as normal.
2. In a new terminal window run "jconsole".
3. After the dialog box comes up asking for connection, click on the remote access button at the bottom.
4. Input the ip address you set to be your DOCKER_HOST_IP:9090 (ex. 0.0.0.0:9090).
5. Click connect.
6. Select insecure connection.
7. Select the MBeans tab at the top.
8. Expand the folder ch.qos.logback.classic until you get to Attributes and Operations.
9. Open the operations Tab.
10. Select the reloadbyfilename option.
11. In the dialog box input the name of your logging configuration file. (Currently logback.xml)
12. Edit logback.xml inside of the docker container for ode and modifiy the log level for whatever logger you wish to turn off to "OFF".
13. Save the file and go back to the jconsole and click the button reloadbyfilename to submit changes.
