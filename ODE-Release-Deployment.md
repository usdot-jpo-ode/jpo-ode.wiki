To deploy the software, use the created release tag to pull down the code, build and deploy it:

1. Pull from `jpo-ode-<releaseVersion>` tag where <releaseVersion> is the desired version tag
```
git checkout -B dev origin/dev
git pull --recurse-submodules=yes
git checkout tags/jpo-ode-<releaseVersion>
git submodule update --recursive
```
Alternatively, you may run the provided script:
```
. ./scripts/fetch-release.sh <releaseVersion>
```

2. Build and deploy the code using the following commands:
```
docker-compose down
docker-compose up --build -d
```
3. Verify running version
Point your browser to http://YourOdeIpAddress:8080/release and verify that the intended version has been deployed. The browser should display the running version similar to the following:
```
{"version":"1.0.1"}
```