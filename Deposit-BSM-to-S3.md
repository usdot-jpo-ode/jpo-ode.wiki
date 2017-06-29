## Goal
The goal of this test is to verify that all the BSM data delivered to the ODE is deposited into the appropriate S3 bucket

1. The ODE imports files containing BSM data (which are deposited in a configures directory). The files are expected to be dropped there by the OBU or RSU.
2. The ODE delivers the BSM (in JSON format) to the subscribers)
3. The depositor receives the JSON BSM from the defined Kafka Stream
4. The depositor packages the JSON into a temporary file and deposits it into the appropriate bucket
5. The resulting file is located in S3 under the defined naming convention.

## Procedure

1. Run the ODE through the docker configuration or local initialization: https://github.com/usdot-jpo-ode/jpo-ode
2. Run the deposit service has highlighted in the README, making sure its pointed to the correct ODE Kafka Topic (j2735BsmRawJson)
3. Deposit a BSM either through the shared file directory or web tool (https://github.com/usdot-jpo-ode/jpo-ode/wiki/Import-Decode-and-Deliver-BSM-Test)
4. Verify within S3 that that file has been deposited accordingly.