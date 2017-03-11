##Submitting TravelerInformationMessages to the Situation Data Warehous
1. Start the ODE normally as described in the main README
2. Open postman or another RESTful service to send requests to the url for TIM messages(localhost:8080/tim)
3. Create a valid TIM message based off of the Template found in the “jpo-ode\data\TIM_Message_Testing_Files” folder referencing the static classes in J2735TravelerInputData class for the required spelling/input fields.
4. Copy and paste that request in the body portion of postman
5. Send the request
6. Check back on the console output of the application to see a valid encoded TIM message hex string
7. You should also see a response from the SDW saying the number of messages that were submitted to the data warehouse.