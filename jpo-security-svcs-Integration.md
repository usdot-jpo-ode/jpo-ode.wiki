# Getting Started
1. Pull the latest from jpo-ode GitHub repository. If cloning for the first time, run the following git clone command:
```bash
git clone --recurse-submodules https://github.com/usdot-jpo-ode/jpo-ode.git
```
If updating an existing clone, run the following:
```bash
git pull
git submodule --recursive
```
2. Set an environment variable for `SEC_CRYPTO_SERVICE_BASE_URI=http://IP:PORT` of Green Hills HSM REST endpoint. You may do that by adding it to your `.env` file. If you do not have a `.env` file in the `jpo-ode` directory, copy `sample.env` file into `.env` and add set the property value there. If you DO NOT want to sight the data, set `SEC_CRYPTO_SERVICE_BASE_URI=UNSECURED`.

3. Run mvn install command to build the application and all dependent submodules. Deploy the application and submodules
or 
Run the shell script `clean-build-and-deploy.cmd` which builds everything and deploys them to Docker containers.

Now you are all set. Sending a TIM to ODE REST endpoint will now sign the message through the security service module before broadcasting it to the field devices.


