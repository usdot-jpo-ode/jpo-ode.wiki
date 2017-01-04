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

1. Identify which folder is designated by the ODE configuration as the ODE inbox folder (or upload folder). If the ODE configuration does not specify a folder, create an inbox folder and modify the configuration to point to it. If the folder exists, delete all the files it may contain. It is assumed that this configuration is set up correctly for the remainder of the tests, unless otherwise specified.
1. Start the ODE. 
1. Start the client application and connect it to the ODE.
1. Drop a file containing ASN.1-encoded BSM data into the inbox folder. 
1. Verify that the client application receives the BSM data in JSON format within two seconds.

 
### File Import
Testing the import functionality is performed through dropping one or multiple files containing known BSM data which is encoded in ASN.1 format. These files may need to be created using a separate utility. The files must contain valid BSM data, must have unique names, and must have the extension '.uper' for the ODE to recognize them.

#### File Ingestion
1. Stop the ODE if it is running. Remove all files from the 'backup' folder of the inbox folder. Drop a number of BSM data files in the inbox folder. Start up the ODE. Verify that the files have disappeared from the inbox folder within 1 second.
1. Start up the ODE if not running. Verify that the inbox folder is empty. Drop one BSM data file in the inbox folder. Verify that the file disappears from the inbox folder within 1 second. 
1. Start up the ODE if not running. Verify that the inbox folder is empty. Drop multiple BSM data files (between 10 and 100). Verify that the files disappear from the inbox folder within 5 seconds.

#### File Backup and Backup management
1. Stop the ODE if it is running. Remove all files from the 'backup' folder of the inbox folder. Drop a number of BSM data files in the inbox folder. Start up the ODE. Verify that the files have been renamed and moved to the 'backup' subfolder of the inbox folder. 
1. Verify that the files in the 'backup' subfolder have been renamed by prepending a 10 digit number to the original name and changing the extension from '.uper' to '.pbo' (e.g., if the original name was 'file.uper', the new name would be '1728446864-file.pbo')

### File Authentication
_NOTE: Currently authentication is not implemented and cannot be tested. This section will be updated when authentication is implemented_

### File Decoding
_NOTE: This test is concerned with the ability to decode the ASN.1 data. It is not meant to verify data validation, sanitization, or other types of processing._

1. Stop the ODE if running. Remove any files in the inbox folder and the backup subfolder of the inbox.
1. Start the ODE. 
1. Connect the client application.
1. Drop a BSM data file in the inbox folder for which all data elements are known. Capture the decoded JSON output in the client application. 
1. Perform a data element by data element comparison between the input BSM data and the JSON output. The test is successful if the data elements have identical values in the two representations.





## Actions and Results