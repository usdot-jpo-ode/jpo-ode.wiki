#Goal
Successfully submit a TravelerInformation message to the ODE to be sent to the Situation Data Warehouse.

##Procedure
1.	Bring up WebApp2 query to see no message exists: https://webapp2.connectedvcs.com/whtools23
2.	Change system name to sdw
3.	Update NW and SE Lat/Longs to fit the tim.serviceRegion JSON object you will be submitting ( or larger reagion)
4.	Change the encoding type to json
5.	Submit a query to show that no messages are present
6.	Start ODE as normal through steps found in the README
7.	Update properties file with username and password for Webapp2/sdw
```
        ode.ddsCasUsername=<SDWUSERNAME>
        ode.ddsCasPassword=<SDWPASSWORD>
```
8.	Open postman or other RESTful service to send requests to the url for TIM messages(localhost:8080/tim)
9.	Create a valid TIM message based off of the Template found in the jpo-ode/data/TIM_Message_Testing_Files folder referencing the static classes in J2735TravelerInputData class for the required spelling/input fields.
10.	For this test, the file “TimTestoldRegion.json” will be used.
11.	Copy and paste that request in the body portion of postman
12.	Send the request
13.	Check back on the console output of the application to see a valid encoded TIM message
14.	Validate the Encoded Tim hex string in the WebApp2 Validator: https://webapp2.connectedvcs.com/validator/
15.	Query WebApp2/SDW for the message that was sent