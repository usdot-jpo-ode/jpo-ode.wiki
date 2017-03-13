#Goal
Successfully submit a TravelerInformation message to the ODE to be sent to the Situation Data Warehouse.

##Procedure
1.	Bring up WebApp2 query to see no message exists: https://webapp2.connectedvcs.com/whtools23
2.	Change system name to sdw, and dialog ID to TravelerInformation.
	[[images/Sdw.png]]
3.	Update NW and SE Lat/Longs to fit the tim.serviceRegion JSON object you will be submitting ( or larger region)
4.	Change the encoding type to json, and click connect at the top of the screen.
5.	Submit a query to show that no messages are present
6.	Update the effective ODE ```application.properties``` file with username and password for Webapp2/sdw. Substitute your username and password for ```<SDWUSERNAME>``` and ```<SDWPASSWORD>```, respectively.      
    `ode.ddsCasUsername=<SDWUSERNAME>`    
    `ode.ddsCasPassword=<SDWPASSWORD>` 
7.	Start ODE as normal through steps found in the README    
8.	Open postman or other RESTful service to send requests to the url for TIM messages(<ode IP address>:8080/tim)
9.	Create a valid JSON object based off of the Template found in the jpo-ode/data/TIM_Message_Testing_Files folder while referencing the static classes in J2735TravelerInputData class for the required spelling/input fields.
11.	Copy and paste the JSON object from step 9 in body of the HTTP request. 
12.	Send the request
13.	Check back on the console output of the application to see a valid encoded TIM message as well as success message logs from SNMP and SDW.
14.	Validate the Encoded Tim hex string in the WebApp2 Validator: https://webapp2.connectedvcs.com/validator/
15.	Query WebApp2/SDW for the message that was sent
[[images/SdwQuery.png]]
