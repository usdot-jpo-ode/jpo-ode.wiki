# Goal

This tests the full end-to-end functionality of the VSD SDC depositor feature. An UPER encoded VSD message will be sent over UDP from a test instance (emulating an OBE or RSE) to an instance running the ODE over IPv6. The ODE will then automatically forward and deposit this message to the SDC.

This expands on the functionality in [Send VSD to SDC Test](https://github.com/usdot-jpo-ode/jpo-ode/wiki/Send-VSD-to-SDC-Test).

## VSD Dialog (production)

- `RSE -----ServiceRequest-----> ODE -----ServiceRequest----> SDC`
- `RSE <----ServiceResponse----- ODE <----ServiceResponse---- SDC` 
- `RSE --------VsdMessage------> ODE --------VsdMessage-----> SDC`

1. RSE sends ServiceRequest to ODE, which forwards it to the SDC.
2. ODE receives ServiceResponse from SDC, and forwards it back to the RSE.
3. RSE sends VSD to ODE, which forwards it to the SDC.

## VSD Dialog (test)

- `Test Server --------VsdMessage------> ODE --------VsdMessage-----> SDC`

1. Tester sends VSD to ODE, which forwards it to the SDC.

## Procedure

This test deposits VSD from ODE to SDC by following the VSD Dialog. In order to demonstrate this functionality, the sample VSD message which originates in Wyoming is sent as a unit test. Once ODE-308 is complete, this process will be automated as a service.

1. Read the VSD deposit test to set up SDC subscription using the SDC web tools. [Send VSD to SDC Test](https://github.com/usdot-jpo-ode/jpo-ode/wiki/Send-VSD-to-SDC-Test)
1. Deploy ODE in an IPv6 environment and create a separate IPv6 test instance to emulate an RSE/OBE.
2. On the RSE emulator instance, obtain a VSDM uper file. 
```curl https://raw.githubusercontent.com/usdot-jpo-ode/jpo-ode/ode-308/data/vsdm.uper > vsdm.uper```
3. Send the VSDM UPER file to the ODE over IPv6. 
```cat vsdm.uper | nc -6u <ode_ip> 46753```
4. Verify the ODE received the message by checking `ode.log`. In the log there should be confirmation of UDP reception as well as a list of JSON BSMs extracted/converted from the VSDM: [Screenshot](screenshot.jpg)
5. Verify the ODE attempted to send the VSD message to the SDC by checking the logs.
6. Return up the SDC web tools page and verify the message was deposited.