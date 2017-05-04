# Goal

Submit a Vehicle Situation Data Message to the SDC.

## Procedure

This test is the deposit half of the RSE to SDC dialog. In order to demonstrate this functionality, the deposit is sent as a unit test.


1. Open the Warehouse Tools on Samanage
  1. Navigate to `webapp2.connectedvcs.com` and go to the Warehouse Tools Set
  2. Click the SDC Subscription tool at the top
  3. Drag the markers into place around your message area
  4. Click connect and then subscribe to SDC.
2. Navigate to the VsdmDepositorSDCTest.java file in the jpo-ode-svcs/ directory in an IDE.
3. Update the lat/long of the sample VehSitDataMessage object
4. Run the class as a JUnit test
5. The test will first send a ServiceRequest message, and then the encoded VSDM.
6. Verify the message was received on the website
7. Verify the VSD message is the same using the Message Validator Tool.