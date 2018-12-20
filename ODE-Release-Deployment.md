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