The goal of this feature is to enable RSU's to receive TIM messages through the ODE. The designed functionality will enable users to implement a RESTful Endpoint to send TIM related messages that would be sent directly to the RSU devices to be decoded for the users.

The following sections highlight the steps that the development team took to design/build the groundwork for this feature. In subsequent sprints, additional TIM fields will be included to represent the entire time message.

User flow: POST /travelerMessage -> Asn.1 TravelerInformation Object -> HEX String -> SMNP SET -> RSU 

Highlighted Subtasks:

- Researching Leidos Code to identify useable/useful components
- Create and Document RESTful Input to populate the ASN.1 TravelerInformation Object
- Endcode TravelerInformation object as a Hex string
- Create PDU containing SNMP parameters, including encoded TIM message
- Send the PDU over SNMP to the RSU for storage and sending to OBUs

Sub-Task Details:

### Researching Leidos Code

Code Evaluated: SDC-SDW Packages, Warehouse Client, DigitalEdge-Platform, WebApp2

Summary: 

- From the evaluation, none of the code available provided much guidance on encoding TIM messages into ASN.1 strings. 
- We discovered that the WebApp2 platform generates an AdvisoryMessage object that contains a TIM message, but it does generate an exposed TIM object. 
- Not able to get access to the WebApp2 Code

Update[2/22/2017]:
- After the previous sprint, we were able to get access to the WebApp2 Code, which proved to be extremely useful in building TIM message objects using the OSS library. While not comprehensive to the J2735 spec, it provided some great use cases for building of functionality.

### Create and Document RESTful Input

- Within our Services, we created an endpoint /travelerMessage that accepts JSON for a TIM message.
- Documentation for the call is highlighted in our new Swagger documentation. The call will be extended in the following sprints to include all TIM fields.
- The call is structured in TravelerMessageController and the JSON is handled in the serializer class TravelerMessage Serializer. It will utilize the OSS classes to construct a TIM Message object according to the TIM ANS.1 parameters documented in the J2735 Spec.

### Encode TravelerInformation and Send to ODE Snmp Service

- Using the ASN.1 OSS Classes, we were able to populate a TravelerInformation object with the fields captured from the JSON endpoint.
- A document exists (SNMP_TIM end to end testing 1/13/2017) that highlights how to send the encoded message through SNMP to the RSU.
- You can also find the details of the commands through the RSU spec. 
- From the JSON, a TravelerInformationSerializer class currently takes the JSON and adds it to a traveler information object.

### Create Protocol Data Unit (PDU) and send it to the RSU via SNMP

- Once the TIM message has been encoded into a hex string, it is wrapped into a PDU along with other parameters (from the JSON). This PDU is then sent to the RSU with the SNMP4j library method ".set()" 




