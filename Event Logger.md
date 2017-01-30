#Logging Framework - Logback

## Log Levels
1. ALL - Logger reports to all levels below
2. DEBUG - Logger reports debug information
3. ERROR - Logger reports error events that may still allow the application to continue running
4. FATAL - Logger reports fatal errors that will cause the application to abort
5. INFO - Logger reports informational messages
6. OFF - Turns off the logger
7. TRACE - Logger reports more specific debug information
8. WARN - Logger reports application warnings

## Current Logging setup
- As it stands, the current logging framework has two separate log files.
The first log file is for application output called ode.log. Application debug
information and backend service messages are output to this file. The second
log file, Events.log contains informational messages pertaining to the 
services a message goes through inside of the system.
- The current setup of the logging framework is very minimal. It contains 
four loggers and two appenders for the respective files. The logback framework
has the ability to set time based file deletion, and rolling archive file naming. 
For the full list of features visit this URL: https://logback.qos.ch/manual/

## Procedure to use new logging functionality

### Steps to turn on/off logging during application runtime.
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
