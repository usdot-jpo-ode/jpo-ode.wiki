# Goal

This tests the full end-to-end functionality of the VSD SDC depositor feature. An UPER encoded VSD message will be sent over UDP from a Blackbox to an instance running the ODE over IPv6. The ODE will then automatically forward and deposit this message to the SDC.

## VSD Dialog (production)

- `OBU -----ServiceRequest-----> ODE -----ServiceRequest----> SDC`
- `OBU <----ServiceResponse----- ODE <----ServiceResponse---- SDC` 
- `OBU --------VsdMessage------> ODE --------VsdMessage-----> SDC`

1. OBU sends ServiceRequest to ODE, which forwards it to the SDC.
2. ODE receives ServiceResponse from SDC, and forwards it back to the OBU.
3. OBU sends VSD to ODE, which forwards it to the SDC.

## Approach 1 (Using Mocked-up Blackbox):

This approach uses a mocked-up Blackbox which sends VSD dialog to ODE which then forwards the dialog to SDC.

1. Open the Warehouse Tools on Samanage.
2. Navigate to `webapp2.connectedvcs.com` and go to the Warehouse Tools Set.
3. Click the SDC Subscription tool at the top.
4. Set the parameters as shown in image 1 below making sure the NW Corner and the SE Corner defines a region which contains the position for the corresponding test VSD message. The one in the image defines Wyoming region.
5. Click the `Connect` button and after connecting, click the `Submit Subscribtion` button to subscribe to SDC.
6. Using an IDE/text editor, open the `application.properties` file located in the `jpo-ode-svcs/src/main/resources/` directory.
7. Update the fields `returnIp` and `returnPort` to where you want to receive the ServiceReponse from SDC. Use IPv4 for returnIp. Update the value for the field `vsdmSenderPort` to what you are using for `returnPort`. Make sure that the firewall rules allow communication through the UDP ports on that ip.
8. Deploy latest ODE in an IPv6 supported instance (Rackspace) and create a separate IPv6 test instance(Rackspace) to emulate an OBU.
9. Open http://<ode-ip>:8080/ in a browser and click `Connect` button to subscribe to bsm kafka topic.
10. On the OBU emulator instance, obtain the `ObuEmulator` folder from:
```https://github.com/usdot-jpo-ode/jpo-ode/tree/ode-308/data/VSDM_Testing/ObuEmulator```
11. From within the `ObuEmulator` folder, run the following commands:   
```a) Command to compile the java file.```  
```    javac -classpath .:commons-codec-1.10.jar VsdDepositorToOde.java```  
```b) Command to run the app that sends VSD dialog to ODE.```  
```    java -classpath .:commons-codec-1.10.jar VsdDepositorToOde```  
12. Verify the ODE received the message by checking `ode.log` as shown in Image (3). In the log there should be confirmation of UDP reception as well as a list of JSON BSMs extracted/converted from the VSDM.
13. Check the SDC web tools page and verify VSD was deposited as shown in Image (1).
14. Check the http://<ode-ip>:8080/ to verify that the BSMs have been received as shown in Image (4).

## Approach 2 (Using Real Blackbox):

This approach uses a real Blackbox which first establishes trust with ODE and once the trust is established, the Blackbox sends multiple VSDs to ODE which then forwards them to SDC for deposit.

1. Same as step 1-6 in Approach 1 above.
2. Get the latest code for ODE in an IPv6 supported environment.
3. Remove the ode portion from docker-compose.yml as ODE will need to be run as a jar file. Running ode inside the docker container caused some issues with retrieving IPV6 address from the packets sent by the Blackbox.
4. Run `docker-compose stop && docker-compose rm -f -v && docker-compose up --build -d && docker-compose ps` to run Kafka and ZooKeeper inside docker containers.
5. Run `mvn -DskipTests=true clean package && java -jar jpo-ode-svcs/target/jpo-ode-svcs-0.0.1-SNAPSHOT.jar` to run ODE from a jar file.
6. Open http://<ode-ip>:8080/ in a browser and click `Connect` button to subscribe to bsm kafka topic.
7. Start sending VSD dialog from the Blackbox to ODE on corresponding IPV6 and port 46753.
8. Verify the ODE received the message by checking `ode.log` as shown in Image (3). In the log there should be confirmation of UDP reception as well as a list of JSON BSMs extracted/converted from the VSDM.
9. Check the SDC web tools page and verify VSD was deposited as shown in Image (1).
10. Check the http://<ode-ip>:8080/ to verify that the BSMs have been received as shown in Image (4).

## Image 1: SDC Subscription Tool
[[images/VSD_SDC_Subscription.png]]

## Image 2: Connected Vehicle Message Validator Tool
[[images/VSD_Msg_Validator.png]]

## Image 3: ODE Logs
[[images/VSD_Ode_log.png]]

## Image 4: BSM Subscriber Web UI
[[images/Bsm_Deposit.png]]