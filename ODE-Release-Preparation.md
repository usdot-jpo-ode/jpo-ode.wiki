When it's time to release the software to production, the following steps need to be taken by the ODE development team:

1. Switch to `dev` branch which should contain the latest code to be released:
```
git checkout -B dev origin/dev
git pull --recurse-submodules=yes origin
```
2. Release the software which will promote the version, tag the release, prepare for a new development iteration and merge the tagged release to `stage` branch.
```
. ./scripts/release.sh <releaseVersion>
```
where `<releaseVersion>` is the version that we are releasing, for example 1.2.3


