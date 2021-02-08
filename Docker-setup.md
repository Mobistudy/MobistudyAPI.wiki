# Setting up a Mobistudy server with Docker

This is a step-by-step guide to setting up a running Mobistudy server with Docker.
It assumes a good understanding of Docker, but it is also meant to be used by those who are learning.
As there is a not a solution that will satisfy all possible requirements, here we show some possible setups.

Mobistudy comes with 2 Docker images, one for MobistudyAPI and one for MobistudyWeb.
In addition, it needs ArangoDB to be running and accessible from MobistudyAPI and, depending on the cases, a reverse proxy for serving both the web and the API.

## Preaparing the server

We suppose that the server has some Debian-like Linux installed. Different instructions are needed for other environments.

### Install docker
This is a summary of https://docs.docker.com/install/linux/docker-ce/ubuntu/.
On other opearting systems, follow Docker's official guides.

Uninstall older versions:
```bash
sudo apt-get remove docker docker-engine docker.io containerd runc
```

Add dependencies:
```bash
sudo apt-get update

sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg-agent \
    software-properties-common

curl -fsSL https://download.docker.com/linux/debian/gpg | sudo apt-key add -
```

install docker, stable release:
```bash
sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/debian \
   $(lsb_release -cs) \
   stable"
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io
```

Check that it's installed:
```bash
docker run hello-world
```

Run Docker on boot:
```bash
sudo systemctl enable docker
```

Allow non root users to run Docker (see https://docs.docker.com/install/linux/linux-postinstall/).
Create the docker group
```bash
sudo groupadd docker
```

add your user to the group
```bash
sudo usermod -aG docker USER
```

You can check with
```bash
id USER
```

Now logout and login again and run:
```bash
docker run hello-world
```
You should be good to go.

## Clone the repos

We assume git is installed as command line tool. If not, install it.
See [this guide](https://www.digitalocean.com/community/tutorials/how-to-install-git-on-ubuntu-18-04) for Ubuntu.

```bash
git clone https://github.com/Mobistudy/MobistudyAPI.git ./API
git clone https://github.com/Mobistudy/MobistudyWeb.git ./WEB
```

## Setup encryption at rest

### Create an encrypted volume

Download veracrypt console from: https://www.veracrypt.fr/en/Downloads.html

Install the package if it exists (`sudo apt install ./name.deb`), or use the manual installation process otherwise.

Follow the instructions [here](https://kifarunix.com/how-to-use-veracrypt-on-command-line-to-encrypt-drives-on-ubuntu-18-04/).

Create an encrypted volume with:
```bash
veracrypt -t -c
```
Next:
* Choose 1: normal.
* Enter a path, for example ./mobidata
* Enter size of the volume: for example 10G
* Encryptiuon algorithm: AES
* Hash algorithm: SHA-512
* Filesystem: Ext4
* Leave PIM and keyfile path emtpy.

Create a folder where to mount the encrypted volume, for example:
```bash
sudo mkdir ./datamnt
```

Next, mount the encrypted volume:
```bash
veracrypt PATH_TO_VOLUME_FILE ./datamnt
```
Enter the password and skip PIM andd keyfile.

This will likely mount the folder as root and you won't be able to write in it, so change the owner and group back to the current user:
```bash
chown USER datamnt
chown :GROUP datamnt
```
Now you should be able to cd into datamnt and read and write files there.

### (optional) Tell docker to use the encrypted folder

This may be needed if you want to keep data into containers or volumes.

Create a directory inside datamnt called docker
```bash
mkdir docker
```

Instructions taken from [here](https://www.guguweb.com/2019/02/07/how-to-move-docker-data-directory-to-another-location-on-ubuntu/):
```bash
sudo service docker stop
```

Add a file named daemon.json under the directory /etc/docker. The file should have this content:
```json
{ 
   "data-root": "/path/to/your/docker" 
}
```

Copy the content of the old folder:
```bash
sudo rsync -aP /var/lib/docker/ /path/to/your/docker
```

Start docker:
```bash
sudo service docker start
```

## Setup containers

### Create a virtual network

We need a virtual network, let's call it mobinet

```bash
docker network create mobinet
```

### Start ArangoDB

First create either a volume or a folder inside the encrypted partition where to store the database data permanently

Run a Docker container with ArangoDB, make sure the root password is well set:
```bash
docker run -e ARANGO_ROOT_PASSWORD=xxxxxxxxx -d \
      -v path/to/folder/or/volume:/var/lib/arangodb3 \
      --name mobidb \
      --net=mobinet \
      arangodb:3.7
```

Check that it's runninng with:
```bash
docker ps
```

If it's the first time you run it, you need to initialise the database.
Open the arango shell with:
```bash
docker exec -it mobidb arangosh --server.password xxxxxxxxx 
```

And then run the following script:
```javascript
db._createDatabase("mobistudy");
var users = require("@arangodb/users");
users.save("mobistudy", "xxxxxxxxx");
users.grantDatabase("mobistudy", "mobistudy");
```
Exit with `exit`.


## Compile and run the API

First create either a volume or a folder inside the encrypted partition where to store the server logs data permanently.

Compile the mobistudy API:
```bash
docker build -t mobistudyapi .
```

Then you run the API with the following. Make sure to set all passwords correctly
```bash
docker run -d \
    -v path/to/folder/or/volume:/usr/src/app/logs \
	  --net=mobinet \
    -e WEB_CLUSTER=true \
    -e LOGS_FOLDER=logs \
    -e LOGS_ROTATIONSIZE=5M \
	  -e LOGS_LEVEL=30 \
    -e AUTH_SECRET=xxxxx \
    -e AUTH_TOKEN_EXPIRES="30 days" \
	  -e AUTH_ADMIN_EMAIL="admin@mobistudy.org" \
	  -e AUTH_ADMIN_PASSWORD="aaaaaaaa" \
	  -e DB_HOST=mobidb \
	  -e DB_PORT=8529 \
    -e DB_NAME=mobistudy \
    -e DB_USER=mobistudy \
    -e DB_PASSWORD=xxxxxxxxx \
    -e OUTLOOK_EMAIL=mobsitudy@mau.se\
    -e OUTLOOK_PASSWORD=zzzzzzzz \
    --name mobiapi \
    mobistudyapi
```
If you connect to host/api you should now see a reply.

Notice that we did specify the DB host as `mobidb`, which is automatically created by Docker within the network.


If you have the logs stored in a volume and want to look into the logs, you can list the files with:
```bash
docker run --rm -i -v=mobistudylogsvolume:/tmp/myvolume busybox find /tmp/myvolume
```
And open one file with:
```bash
docker run --rm -i -v=mobistudylogsvolume:/tmp/myvolume busybox cat /tmp/myvolume/app.log
```


## Add web interface and reverse proxy
We will use Caddy as reverse proxy also because it support Letsencrypt certificates.

Compile the web interface container:
```bash
docker build -t mobistudyweb .
```

Then create a [caddyfile](https://caddyserver.com/docs/caddyfile) somewhere on your system, like the following:
```
# Simple HTTP (not secure)
:80
root * /var/www
reverse_proxy /api/* mobiapi:8080 {
 header_up Host {http.reverse_proxy.upstream.hostport}
}
file_server
```

Run it:
```bash
docker run  -d \
-p 80:80 \
-v path/to/Caddyfile:/etc/caddy/Caddyfile \
-v path/to/folder/or/volume:/data \
--net=mobinet \
--name mobiweb \
mobistudyweb
```

To support Letsencrypt:

```
# Simple HTTP (not secure)
app.mobistudy.org
root * /var/www
reverse_proxy /api/* mobiapi:8080 {
 header_up Host {http.reverse_proxy.upstream.hostport}
}
file_server
```

and run it on the HTTPS port instead
```bash
docker run  -d \
-p 443:443 \
-v path/to/Caddyfile:/etc/caddy/Caddyfile \
-v path/to/folder/or/volume:/data \
--net=mobinet \
--name mobiweb \
mobistudyweb
```

## Setup backup


## Clean up Docker mess

If you need to cleanup docker stuff:

```
docker rm $(docker ps -a -q)
docker rmi $(docker images -q)
docker system prune -a
docker system prune --volumes
```

Be aware that removing the docker instances will remove also the persistent files, therefore the DB and the logfiles unless you have placed these outside of the containers.


## Docker compose

Here is a docker-compose configuration file that puts everything together.
Given that it is not possible to copy files among containers with docker-compose, we mount an external volume and use that for keeping the static content of the website.
It assumes that initarango.js has been created in the host machine.

Remeber to customise this file according to your actual environment.
 
```yaml
version: '3'
services:
  mobistudyarango:
    image: arangodb:3.4
    environment:
      - ARANGO_ROOT_PASSWORD=pazzw0r
    restart: unless-stopped
    volumes:
      - "path/to/arango/:/var/lib/arangodb3"
      - "/path/to/arango/initarango.js:/docker-entrypoint-initdb.d/initarango.js"
  mobistudyapi:
    build: https://github.com/Mobistudy/MobistudyAPI.git
    ports:
      - 80:8080
    environment:
      - WEB_CLUSTER=true
      - LOGS_FOLDER=logs
      - LOGS_ROTATIONSIZE=5M
      - AUTH_SECRET=xxxxx
      - AUTH_TOKEN_EXPIRES=30 days
      - AUTH_ADMIN_EMAIL=admin@mobistudy.org
      - AUTH_ADMIN_PASSWORD=adminpassword
      - DB_HOST=mobistudyarango
      - DB_PORT=8529
      - DB_NAME=username
      - DB_USER=password
      - DB_PASSWORD=pazzw0r
      - GMAIL_EMAIL=mobistudy@gmail.com
      - GMAIL_CLIENTID=wwwwwwwwww
      - GMAIL_PROJECTID=mobsitudy
      - GMAIL_SECRET=vvvvvvvvvvvvv
      - GMAIL_REFESHTOKEN=uuuuuuuuuuuu
    restart: unless-stopped
    depends_on:
      - mobistudyarango
    volumes:
      - "path/to/logs/:/usr/src/app/logs"
      - staticweb:/usr/src/app/public
  mobistudyweb:
    build: https://github.com/Mobistudy/MobistudyWeb.git
    command: /bin/sh -c "rm -rf /usr/share/nginx/html && cp -a /usr/share/nginx/html/. /usr/src/app/public/" # here we do not run the web server, but we copy the static content into the volume
    volumes:
      - staticweb:/usr/src/app/public/
    depends_on:
      - mobistudyapi
volumes:
  staticweb:
```

To run it:

```bash
docker-compose build mobistudy
docker-compose up --no-deps -d mobistudy
```

If this fails, retry. Sometimes Arango takes some time to create all the needed folders and is not ready when the API tries to connect to it.

## Harden security

Here we explain some tricks to make the installation more secure.

### HTTPS with letsencrypt

TBD

### Encrypt log files and database

TBD

The strategy here is to use an encrypted volume on the host computer.
Supposing the host uses Linux:



### Store passwords with Docker secrets

TBD

Guidelines: [here](https://medium.com/lucjuggery/from-env-variables-to-docker-secrets-bc8802cacdfd)

### Use non root

This is still experimental, so you wouldn't probably do it in production.
We haven't tested it with mobistudy.

Create a user:

```
useradd -m mobistudy
```

As mobistudy user:

```
curl -sSL https://get.docker.com/rootless | sh
```

Run `id` to know what id the user has, then run docker as non-root:

```
export XDG_RUNTIME_DIR=/tmp/docker-ID
export PATH=/home/mobistudy/bin:$PATH
export DOCKER_HOST=unix:///tmp/docker-ID/docker.sock

/home/mobistudy/bin/dockerd-rootless.sh --experimental --storage-driver vfs
```
This should be done in a script and run in the background.

Now you can run docker using mobistudy as a user.


