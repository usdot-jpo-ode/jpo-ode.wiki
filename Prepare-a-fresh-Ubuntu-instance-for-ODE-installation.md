## Goal

Prepare a fresh Ubuntu instance for running the ODE by installing Maven, Docker, Docker-Compose, and Java 8.

## Procedure

Run the following commands, in order.

### 1. Update apt
```
sudo apt update
```

### 2. Install Maven and verify version
```
sudo apt install maven
mvn -version
```

### 3. Install Docker
```
sudo apt install docker.io
```

### 4. Install Docker-Compose
```
sudo -i
curl -L https://github.com/docker/compose/releases/download/1.18.0/docker-compose-`uname -s`-`uname -m` > /usr/bin/docker-compose
exit
sudo chmod +x /usr/bin/docker-compose
```


### 5. Install Oracle Java 8
```
sudo add-apt-repository ppa:webupd8team/java
sudo apt update
sudo apt install oracle-java8-installer
export JAVA_HOME=/usr/lib/jvm/java-8-oracle
```


### 6. Restart Docker Daemon
#### IMPORTANT! Must log out then log back in before doing this step to allow the permissions change from step 4 to take effect.
```
sudo service docker restart
```


### 7. From here, follow the ODE install and build instructions in the [README](https://github.com/usdot-jpo-ode/jpo-ode#getting-started).

---
## Change history:

- 8/9/18 - Minor edits: fixing typos in some commands
- 12/26/17 - Updated docker-compose version to 1.18.0
- 9/12/17 - Changed docker-compose version to 1.16.1 and minor edits.