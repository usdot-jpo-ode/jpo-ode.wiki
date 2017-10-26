## Goal

Run the ODE using the ASN codec module and decode BSMs and TIMs from RSU log files.

## Procedure

### 1. Create and move to a new directory.

```bash
mkdir myNewDirectory
cd myNewDirectory
```

### 2. Recursively clone branch ode-587 (TODO - this will become develop) 

```bash
git clone --recurse-submodules https://github.com/usdot-jpo-ode/jpo-ode.git
```

### 3. Move to the jpo-ode directory

```bash
cd jpo-ode
```

### 4. Set environment variables (either locally using export VAR= or in the _.env_ file)

`DOCKER_SHARED_VOLUME`= &lt; path to jpo-ode directory &gt;
Note: `DOCKER_SHARED_VOLUME` must be in Linux format. If you are running on a Windows machine, valid Linux format would be something like: `/C/Users/username/jpo-ode`.

[`DOCKER_HOST_IP`](https://github.com/usdot-jpo-ode/jpo-ode/wiki/Docker-management#obtaining-docker_host_ip)= &lt; local ip address of the host machine &gt;

### 5. Edit metadata.broker.list value

Open up adm.properties and change `metadata.broker.list` to your DOCKER_HOST_IP address followed by :9092. For example:
`metadata.broker.list=192.168.1.11:9092`

Repeat for aem.properties

### 6. Add J2735 schema file
Copy your copy of the J2736 schema spec to `jpo-ode/asn1_codec/asn1c_combined` directory and name it `J2735_201603DA.ASN`

### 7. Build everything

```bash
docker-compose rm -fvs

# Build s3-depositor
cd jpo-s3-deposit
mvn clean compile assembly:single install

# Build ODE
cd ../
mvn clean install -DskipTests

docker-compose up --build -d
docker-compose ps
```

You should see _at least_ the following containers with status "Up":

```
jpoode_adm_1               /bin/sh -c bash -c '/home/ ...   Up
jpoode_aem_1               /bin/sh -c bash -c '/home/ ...   Up
jpoode_kafka_1             start-kafka.sh                   Up       0.0.0.0:9092->9092/tcp
jpoode_ode_1               /bin/sh -c bash -c 'start- ...   Up       0.0.0.0:46753->46753/udp, 0.0.0.0:46800->46800/udp, 0.0.0.0:5555->5555/udp, 0.0.0.0:6666->6666/udp, 0.0.0.0:8080->8080/tcp,
                                                                     0.0.0.0:9090->9090/tcp
jpoode_zookeeper_1         /bin/sh -c /usr/sbin/sshd  ...   Up       0.0.0.0:2181->2181/tcp, 22/tcp, 2888/tcp, 3888/tcp
```

### 8. Navigate to the web UI at localhost:8080 and upload a file

After files are uploaded, you will see them appear in the relevant UI section.

You may also post a TIM REST call to broadcast TIM message to RSUs and deposit it to SDW.