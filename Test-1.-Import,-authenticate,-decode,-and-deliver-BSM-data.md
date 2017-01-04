## Goal
The goal of this test is to verify that all the BSM data delivered to the ODE is imported, authenticated, decoded and delivered to the ODE client(s) subscribed to this data.
The following major functionality is verified by this test:
1. The ODE imports files containing BSM data (which are deposited in a predefined directory by the OBEs)
2. The ODE authenticates the files 
3. The ODE decodes the files (from ASN.1 to JSON format)
4. The ODE places each BSM (in JSON format) on a messaging queue (Kafka)
5. The ODE delivers each BSM (in JSON format) to the subscribers

## Scope and limitations
1. This test covers user stories 
2. This is not a performance test. It is assumed that the files to be imported are few and updated / added infrequently.
3. The authentication of files may be implemented in later sprints. Lack of authentication shall not cause the test to fail.
4. This test is performed with one subscriber. Multiple subscribers are subject of another test.


## Procedure
### Acceptance Test
_NOTE: Failure of any step in the Acceptance Test automatically leads to the failure of the entire Test 1._

1. Identify which folder is designated by the ODE configuration as the ODE inbox folder (or upload folder). If the ODE configuration does not specify a folder, create an inbox folder and modify the configuration to point to it. If the folder exists, delete all the files it may contain.
1. Start the ODE. 
1. Start the client application and connect it to the ODE.
1. Drop a file containing ASN.1-encoded BSM data into the inbox folder. 
1. Verify that the client application receives the BSM data in JSON format within two seconds.

 
### File Import
#### File Ingestion
#### File Backup and Backup management
### File Authentication
### File Decoding
### BSM Data Delivery




## Actions and Results