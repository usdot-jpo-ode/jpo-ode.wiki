


### Update apt
sudo apt update


### Install maven
sudo apt install maven
maven -version


### Install docker
sudo apt install docker.io


### Install docker-compose
sudo -i      # enter sudo mode
curl -L https://github.com/docker/compose/releases/download/1.12.0/docker-compose-`uname -s`-`uname -m` > /usr/bin/docker-compose
exit           # exit sudo mode
sudo chmod +x /usr/bin/docker-compose


### Install oracle java 8
sudo add-apt-repository ppa:webupd8team/java
sudo apt update
sudo apt install oracle-java8-installer
export JAVA_HOME=/usr/lib/jvm/java-8-oracle


### Clone code
git clone https://github.com/usdot-jpo-ode/jpo-ode.git
git clone https://usdot-jpo-ode@bitbucket.org/usdot-jpo-ode/jpo-ode-private.git

## Start docker daemon
## must logout then log back in before doing this!
sudo service docker restart


## Build
cd jpo-ode-private/
mvn clean
mvn install

cd ../jpo-ode
docker-compose stop
docker-compose rm -f -v
mvn clean install
docker-compose up --build -d
docker-compose ps
