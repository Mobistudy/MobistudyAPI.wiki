# Setting up a Mobistudy server with Docker

This is a step-by-step guide to setting up a running Mobistudy server with Docker.
It assumes a good understanding of Docker, but it is also meant to be used by those who are learning.
As there is a not a solution that will satisfy all requirements, here we show some possible setups.

Mobistudy comes with 2 Docker images, one for MobistudyAPI and one for MobistudyWeb.
In addition, it needs Arango to be running and accessible from MobistudyAPI and, depending on the cases, a reverse proxy for serving both the web and the API.

## Starting Arango

Run a Docker container with Arango:

```
docker run -e ARANGO_ROOT_PASSWORD=xxxxxxxxx -d \
      -v /local/path/to/arangofiles:/var/lib/arangodb3 \
      --name mobistudyarango \
      arangodb:3.4
```

The first time you run it, you will need to initialise the database.
You can do it by creating an arangosh script like the following:

```javascript
db._createDatabase("mobistudy");
var users = require("@arangodb/users");
users.save("mobistudy", "xxxxxxxxx");
users.grantDatabase("mobistudy", "mobistudy");
```

You can call this file: initarango.js.

Then call: 

```bash
docker exec -it mobistudyarango arangosh --server.password xxxxxxxxx --javascript.execute initarango.js
```

to execute the arangosh script.

Alternatively, you can copy this file into /docker-entrypoint-initdb.d/ of the container instance, the script will be executed automatically at initiation:

```bash
docker run -e ARANGO_ROOT_PASSWORD=xxxxxxxxx -d \
      -v /local/path/to/arangofiles:/var/lib/arangodb3 \
	  -v /local/path/to/initarango.js:/docker-entrypoint-initdb.d/initarango.js \
      --name mobistudyarango \
      arangodb:3.4
```
## Link Arango and the API

Now you need to tell Docker to link the API and the database.

We will not use --link as it is being deprecated, instead, we will create a network:

```bash
docker network create mobistudynetwork
```

Start Arango within that network:

```bash
docker run -e ARANGO_ROOT_PASSWORD=xxxxxxxxx -d \
	-v /local/path/to/initarango.js:/docker-entrypoint-initdb.d/initarango.js \
	-v /local/path/to/arangofiles:/var/lib/arangodb3 \
    --name mobistudyarango \
	--net=mobistudynetwork \
    arangodb:3.4
```

Then you run the API with:

```bash
docker run -d \
    -p 8080:80 \
    -v /local/path/to/logs:/usr/src/app/logs \
	--net=mobistudynetwork \
	-e WEB_PORT=8080 \
    -e WEB_CLUSTER=true \
    -e LOGS_FOLDER=logs \
    -e LOGS_ROTATIONSIZE=5M \
    -e AUTH_SECRET=xxxxx \
    -e AUTH_TOKEN_EXPIRES="30 days" \
	-e AUTH_ADMIN_EMAIL="admin@mobistudy.org" \
	-e AUTH_ADMIN_PASSWORD="aaaaaaaa" \
	-e DB_HOST=mobistudyarango \
	-e DB_PORT=8529 \
    -e DB_NAME=mobistudy \
    -e DB_USER=mobistudy \
    -e DB_PASSWORD=xxxxxxxxx \
    -e GMAIL_EMAIL=mobystudy@gmail.com \
    -e GMAIL_CLIENTID=zzzzzzzzz \
    -e GMAIL_PROJECTID=zzzzzzzzz \
    -e GMAIL_SECRET=zzzzzzzzz \
    -e GMAIL_REFESHTOKEN=zzzzzzzzz \
    --name mobistudyapi
    mobistudyapi
```

Notice that we did specify the host as `mobistudyarango`, which is automatically created by Docker within the network.

## Reverse-proxy API and static web

A nice guide is offered [here](https://medium.freecodecamp.org/docker-nginx-letsencrypt-easy-secure-reverse-proxy-40165ba3aee2)

Let's suppose that the domain is mobistudytest.org and that we want the clinicians' web interface to be served at researcher.mobistudytest.org and the api to be served at api.mobistudytest.org.

We can configure nginx used in MobistudyWeb as both a server for the web interface and reverse proxy for the API.

Now edit, on a server's persistent location, the nginx.conf file:

```
user  nginx;
worker_processes  1;

error_log  /var/log/nginx/error.log warn;
pid        /var/run/nginx.pid;


events {
    worker_connections  1024;
}


http {
  include       /etc/nginx/mime.types;
  default_type  application/octet-stream;
  index         index.html index.htm;
    
  log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                    '$status $body_bytes_sent "$http_referer" '
                    '"$http_user_agent" "$http_x_forwarded_for"';

  access_log  /var/log/nginx/access.log  main;
  
  sendfile   on;
  gzip       on;
  keepalive_timeout  65;
  
  server {
    listen       80;
    server_name researcher.mobistudytest.org;

    location / {
	  root   /usr/share/nginx/html;
      index  index.html index.htm;
    }
  }

  server {
    server_name api.mobistudytest.org;

    location / {
      proxy_pass http://mobistudyapi:8080;
	  proxy_set_header X-Real-IP $remote_addr;
    }
  }
}
```

First, make sure all services are running with no ports published to the outside:

```bash
docker run -e ARANGO_ROOT_PASSWORD=xxxxxxxxx -d \
	-v /local/path/to/initarango.js:/docker-entrypoint-initdb.d/initarango.js \
    -v /local/path/to/arangofiles:/var/lib/arangodb3 \
    --name mobistudyarango \
	-net=mobistudynetwork \
    arangodb:3.4

docker run -d \
    -v /local/path/to/logs:/usr/src/app/logs \
	--net=mobistudynetwork \
	-e WEB_PORT=8080 \
    -e WEB_CLUSTER=true \
    -e LOGS_FOLDER=logs \
    -e LOGS_ROTATIONSIZE=5M \
    -e AUTH_SECRET=xxxxx \
    -e AUTH_TOKEN_EXPIRES="30 days" \
	-e AUTH_ADMIN_EMAIL="admin@mobistudy.org" \
	-e AUTH_ADMIN_PASSWORD="aaaaaaaa" \
	-e DB_HOST=mobistudyarango \
	-e DB_PORT=8529 \
    -e DB_NAME=mobistudy \
    -e DB_USER=mobistudy \
    -e DB_PASSWORD=xxxxxxxxx \
    -e GMAIL_EMAIL=mobystudy@gmail.com \
    -e GMAIL_CLIENTID=zzzzzzzzz \
    -e GMAIL_PROJECTID=zzzzzzzzz \
    -e GMAIL_SECRET=zzzzzzzzz \
    -e GMAIL_REFESHTOKEN=zzzzzzzzz \
    --name mobistudyapi
    mobistudyapi
```


Then run the web with:

```bash
docker run -d \
    -p 80:80 \
	--net=mobistudynetwork \
	-v /path/to/nginx.conf:/etc/nginx/nginx.conf:ro \
	-v /path/to/logs/:/var/log/nginx/ \
	--name mobistudyweb \
	mobistudyweb
```

Here we are also storing the error and acces logs into a mounted file.
It is a good idea to periodically rotate the access log or it will quickly become huge.
Some tips on how to do it [here](https://www.digitalocean.com/community/tutorials/how-to-configure-logging-and-log-rotation-in-nginx-on-an-ubuntu-vps).


### Restart on failure

It is a good idea to try to auto restart the container if it crashes.
Just add the following to each docker run declaration:

```
--restart=on-failure:3
```

This retries 3 times after giving up.
Use `--restart=always` to retry always.


## Docker compose

We have created a docker-compose.yml file that will come handy.
It assumes that initarango.js and nginx.conf files have been created in the host machine.

Remeber to customise this file according to your actual environment.
 
```yaml
version: '3'
services:
  mobistudyarango:
    image: arangodb:3.4
      environment:
        - ARANGO_ROOT_PASSWORD=xxxxxxxxx
      restart: on-failure
      networks:
        - mobistudynet
    volumes:
      - "/local/path/to/arangofiles:/var/lib/arangodb3"
      - "/local/path/to/initarango.js:/docker-entrypoint-initdb.d/initarango.js"
  mobistudyapi:
    build: https://github.com/Mobistudy/MobistudyAPI.git
      environment:
      - WEB_CLUSTER=true
      - LOGS_FOLDER=logs
      - LOGS_ROTATIONSIZE=5M
      - AUTH_SECRET=xxxxx
      - AUTH_TOKEN_EXPIRES="30 days"
      - AUTH_ADMIN_EMAIL="admin@mobistudy.org"
      - AUTH_ADMIN_PASSWORD="aaaaaaaa"
      - DB_HOST=mobistudyarango
      - DB_PORT=8529
      - DB_NAME=mobistudy
      - DB_USER=mobistudy
      - DB_PASSWORD=xxxxxxxxx
      - GMAIL_EMAIL=mobystudy@gmail.com
      - GMAIL_CLIENTID=zzzzzzzzz
      - GMAIL_PROJECTID=zzzzzzzzz
      - GMAIL_SECRET=zzzzzzzzz
      - GMAIL_REFESHTOKEN=zzzzzzzzz
     restart: on-failure
     depends_on:
       - mobistudyarango
     networks:
       - mobistudynet
     volumes:
       - "/local/path/to/logs:/usr/src/app/logs"
  mobistudyweb:
    build: https://github.com/Mobistudy/MobistudyWeb.git
      ports:
        - 80:80
      networks:
        - mobistudynet
      volumes:
        - "/path/to/nginx.conf:/etc/nginx/nginx.conf:ro"
        - "/path/to/logs/:/var/log/nginx/"
      depends_on:
       - mobistudyapi
networks:
  mobistudynet:
```

To run it:

```bash
docker-compose build mobistudy
docker-compose up --no-deps -d mobistudy
```

Please, be aware that this will likely fail the first time because Arango takes some time to create the database. In that case, restarting the containers should work.

TODO: make the startup more resilient on the API side, with some retries.

TODO: it would be nice to have those configuration files on a separate Dockerfile and properly parametrised with env variables and/or secrets. It would also be good to have this Docker compose configuration file generalised and with parameters.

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


