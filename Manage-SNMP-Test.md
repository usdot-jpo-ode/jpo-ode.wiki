## Goal
The goal of this test is to verify the features included with an RSU heartbeat service.

The following major functionality is verified by this test:

1. Using the web application, a user can ping a RSU and receive a response
2. Using a RESTful call, a user can ping a RSU an receive a response.

## Procedure
### Acceptance Test

1. With the ODE running, go to the root level url (localhost:8080/)
2. Enter in the IP of RSU in the first text box. If you are testing with the RSU simulator, the IP is 24.56.178.134
3. Enter the OID that are you expecting the retrieve. If you are testing with the RSU simulator, you can use 1.3.6.1.2.1.1.6.0 to get a description.
4. Click the submit button
5. Text should show up underneath the submit button displaying the OID and resulting content.
6. Within a browser or curl terminal request, you should be able to make the same call at the url /rsuHeartbeat?ip=24.56.178.134&oid=1.3.6.1.2.1.1.6.0