# Goal

This tests the full end-to-end functionality of the VSD SDC depositor feature. An UPER encoded VSD message will be sent over UDP from a test instance (emulating an OBU or RSE) to an instance running the ODE over IPv6. The ODE will then automatically forward and deposit this message to the SDC.

This expands on the functionality in [Send VSD to SDC Test](https://github.com/usdot-jpo-ode/jpo-ode/wiki/Send-VSD-to-SDC-Test).

## VSD Dialog (production)

- `OBU -----ServiceRequest-----> ODE -----ServiceRequest----> SDC`
- `OBU <----ServiceResponse----- ODE <----ServiceResponse---- SDC` 
- `OBU --------VsdMessage------> ODE --------VsdMessage-----> SDC`

1. OBU sends ServiceRequest to ODE, which forwards it to the SDC.
2. ODE receives ServiceResponse from SDC, and forwards it back to the OBU.
3. OBU sends VSD to ODE, which forwards it to the SDC.

## VSD Dialog (test)

- `Test Server --------VsdMessage------> ODE --------VsdMessage-----> SDC`

1. Tester sends VSD to ODE, which forwards it to the SDC.

## Approach 1 (Using Mock Blackbox):

This approach uses a mocked-up Blackbox which sends VSD dialog to ODE which then forwards the dialog to SDC.

1. Read the VSD deposit test to set up SDC subscription using the SDC web tools. [Send VSD to SDC Test](https://github.com/usdot-jpo-ode/jpo-ode/wiki/Send-VSD-to-SDC-Test)
1. Deploy ODE in an IPv6 environment and create a separate IPv6 test instance to emulate an OBU.
2. Open http://162.242.218.130:8080/ in a browser and click `Connect` button to subscribe to bsm kafka topic.
3. On the OBU emulator instance, obtain the `ObuEmulator` folder from:
```https://github.com/usdot-jpo-ode/jpo-ode/tree/ode-308/data/VSDM_Testing/ObuEmulator```
4. From within the `ObuEmulator` folder, run the following commands:   
```a) Command to compile the java file.```  
```    javac -classpath .:commons-codec-1.10.jar VsdDepositorToOde.java```  
```b) Command to run the app that sends VSD dialog to ODE.```  
```    java -classpath .:commons-codec-1.10.jar VsdDepositorToOde```  
5. Verify the ODE received the message by checking `ode.log`. In the log there should be confirmation of UDP reception as well as a list of JSON BSMs extracted/converted from the VSDM.
6. Verify the ODE attempted to send the VSD message to the SDC by checking the logs.
7. Check the SDC web tools page and verify the message was deposited.
8. Check the http://162.242.218.130:8080/ to verify that the BSMs have been received.

## Image 1: SDC Subscription Tool
[[images/VSD_SDC_Subscription.png]]

## Image 2: Connected Vehicle Message Validator Tool
[[images/VSD_Msg_Validator.png]]

## Image 3: ODE Logs
[[images/VSD_Ode_log.png]]

## Image 4: BSM Subscriber Web UI
[[images/Bsm_Deposit.png]]