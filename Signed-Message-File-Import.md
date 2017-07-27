To import a signed message from a file:

1. Visit the web UI at ODE_IP:8080 and use the File Upload widget to import your file.

**Note**
Uploading a file no longer requires the user to specify header information. The ODE now automatically attempts to detect file type and handle appropriately.

2. Upon successful upload and decoding, the JSONified contents will appear on the web UI as in the picture below.

![Signed Message Upload Screenshot](images/signedMsgUpload.png)

3. Note the new metadata fields in the BSM:
```
{
	"metadata": {
		"generatedAt": "2017-0714T15:46:47.707Z[UTC]",
		"logFileName": "signed_bsm.coer",
		"payloadType": "us.dot.its.jpo.ode.plugin.j2735.J2735Bsm",
		"serialId": {
			"streamId": "8375ca99-8e7d-4847-908e-0df12d03dd6d",
			"bundleSize": 1,
			"bundleId": 0,
			"recordId": 0,
			"serialNumber": 0
		},
		"receivedAt": "2017-07-27T12:03:35.509Z",
		"schemaVersion": 1
	}
}
```