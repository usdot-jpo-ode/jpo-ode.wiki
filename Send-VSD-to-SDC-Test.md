# Goal

Submit a Vehicle Situation Data Message to the SDC.

## VSD Dialog
1. `ODE -----ServiceRequest-----> SDC` : ODE sends VSD ServiceRequest to SDC.
2. `ODE <----ServiceResponse----- SDC` : ODE receives VSD ServiceResponse from SDC.
3. `ODE --------VsdMessage------> SDC` : ODE sends the actual VSD Message to SDC.

## Procedure

This test deposits VSD from ODE to SDC by following the VSD Dialog. In order to demonstrate this functionality, the sample VSD message which originates in Wyoming is sent as a unit test. Once ODE-308 is complete, this process will be automated as a service.

1. Open the Warehouse Tools on Samanage.
2. Navigate to `webapp2.connectedvcs.com` and go to the Warehouse Tools Set.
3. Click the SDC Subscription tool at the top.
4. Set the parameters as shown in image 1 below making sure the NW Corner and the SE Corner defines a region which contains the position for the corresponding test VSD message. 
5. Click the `Connect` button and after connecting, click the `Submit Subscribtion` button to subscribe to SDC.
6. Using an IDE/text editor, open the VsdmDepositorTest.java file located in the `jpo-ode/jpo-ode-svcs/src/test/java/us/dot/its/jpo/ode/vsdm/` directory.
7. Update the fields `returnIp` and `returnPort` to where you want to receive the ServiceReponse from SDC. Update the value for the field `vsdmSenderPort` to what you are using for `returnPort`. Also, make sure that the network firewall allows incoming messages through the UDP port on that ip.
8. Update the lat/lon (`DEFAULT_LAT` and `DEFAULT_LON`) for the test VSD message if needed.
9. Run the unit test file named VsdmDepositorTest.java through command line using the command `mvn -pl jpo-ode-svcs -Dtest=VsdmDepositorTest#testVsdmDepositor test`
10. The ODE sends Vsd Message to SDC by following the Vsd Dialog.
11. Verify the message was received on the SDC Subscription tool.
12. Verify the VSD message received on SDC is the same using the Message Validator Tool as shown in image 2 below.

## Image 1: SDC Subscription Tool
[[images/VSD_SDC_Subscription.png]]

## Image 2: Connected Vehicle Message Validator Tool
[[images/VSD_Msg_Validator.png]]