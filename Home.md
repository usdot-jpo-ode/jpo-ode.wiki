# Welcome to the jpo-ode wiki!

This is the home of the most up-to-date technical information about the project. 

To add or modify a document, clone https://github.com/usdot-jpo-ode/jpo-ode.wiki.git.

To document a new feature that was added to the code base, create a new wiki page online or create a [MarkDown](https://en.wikipedia.org/wiki/Markdown) file in the root folder of the wiki repo (offline) and add a link to it to the corresponding summary page. Commit both files to the master branch of the git wiki and push it to GitHub.

To modify an existing file, modify the page online or on your local repo and commit and push to GitHub.

If you need to provide supporting files, add the files to the _files_ folder. If you need to provide supporting images, add the images to the _images_ folder. Provide a link to the supporting file or image in your markdown/wiki page. **Note**: To add files or images, you are required to clone the wiki repo. You will not be able to do it online.

### Categories

#### Installation/Configuration
- [Prepare Ubuntu for ODE](Prepare-a-fresh-Ubuntu-instance-for-ODE-installation)
- [Link host directory to Docker directory](Link-host-directory-to-Docker-directory)
- [Using the .env configuration file](Using-the-.env-configuration-file)
- [Docker fix for SSL issues due to corporate network](Docker-fix-for-SSL-issues-due-to-corporate-network)
- [Build and install the ODE with the open-source ASN encoder/decoder module](Run-the-ODE-using-the-ASN-codec-module)

#### SDW Depositor Module
- [Migrating from SDW websocket depositor to SDW Depositor Submodule](Migrating-from-SDW-websocket-depositor-to-SDW-Depositor-Submodule)

#### Testing
- [Using the ODE test harness](Using-the-ODE-test-harness)

#### REST API
- [Swagger Document](https://usdot-jpo-ode.github.io/)

#### Log Files
- [Import RSU log file of BSMs and IEEE metadata](Import-BSMs-from-RSU-log-file)
- [Import RSU log file of TIMs and IEEE metadata](Import-TIMs-from-RSU-log-file)
- [Log File Changes for schemaVersion=4](Log-File-Changes-(schemaVersion=4))

#### Message Types
- [ODE JSON Output Schemas](ODE-JSON-Output-Schemas)

#### BSM
- [Import, decode, and deliver BSM](Import-Decode-and-Deliver-BSM-Test)
- [Receive BSMs over UDP](Receive-BSMs-over-UDP)
- [Signed Message File Import](Signed-Message-File-Import)
- [RSU received BSM over UDP and decode](RSU-to-ODE-over-UDP-ingest-and-decoding)
- [Local integration testing for decoding UPER encoded BSM JSON](Integration-testing-for-decoding-UPER-encoded-BSM-JSON-string)
#### TIM

- [Delete TIM on RSU](Delete-TIM-on-RSU-test)
- [Sending TIM to RSU](Sending-TIM-to-RSU-Test)
- [Submit TIM to SDW](Submit_TIM_To_SDW-Test)
- [Query RSU for set TIMs](Query-RSU-for-set-TIMs)
- [TIM REST endpoint changes](TIM-REST-Endpoint-Changes)
- [Add RSU credentials to ODE configuration](Add-RSU-credentials-to-ODE-configuration)

#### VSD

- [Receive VSD via UDP and deposit to SDC](Receive-VSD-via-UDP-and-deposit-to-SDC)

#### ISD 

- [Receive ISD via UDP and deposit to SDC](Receive-ISD-via-UDP-and-deposit-to-SDC)

#### Event Logger

- [Change log level](Event-Logger-Test)

#### Privacy Module

- [Filter BSMs through PPM module](Filter-BSMs-through-PPM-module)
- [Geofence Filtering for PPM](Geofence-Filtering-for-PPM)

#### Decoding a BSM using the open-source ASN1c compiler

- [Decode a file with asn1c](Decode-a-file-with-asn1c)

#### RSU Heartbeat

- [Manage RSU via SNMP](Manage-SNMP-Test)

#### Documentation

- [[QA|JPO ODE QA Documents]]
- [[Helpful Links|USDOT-JPO-ODE]]
- [ECDSA Primer](ECDSA-Primer)
