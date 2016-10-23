# Set-up Middleware EasyPark

## Package requirement

* Linux
* Docker 1.12.2

## Architecture

1. MySQL
2. LDAP
3. RabbitMQ
4. PHP
5. NGINX
6. Traefik

## MySQL

## LDAP Configuration

### MySQL LDAP

création d'un user et la base de donnée associé
CREATE USER 'openldap'@'localhost' IDENTIFIED BY 'yourpassword';
CREATE DATABASE ID NOT EXISTS openldap;
GRANT ALL PRIVILEGES ON openldap.* TO 'openldap'@'localhost';
FLUSH PRIVILEGES;
exit

/
### LDAP container

`docker run --volume /data/slapd/database:/var/lib/ldap --volume /data/slapd/config:/etc/ldap/slapd.d --name open-ldap --detach osixia/openldap:1.1.6`

### phpLDAPadmin container

Run a phpLDAPadmin docker image with your ldap docker ldap
`doker run --env PHPLDAPADMIN_LDAP_HOSTS=ip-du-conteneur --env PHPLDAPADMIN_HTTPS=false --detach osixia/phpldapadmin:0.6.11`77

You can access phpLDAPadmin on [phpLDAPadmin](http://localhost:6443)

## RabbitMQ

### Création du conteneur 
Démarrage du conteneur RabbitMQ
`docker run -d --hostname my-rabbit --name some-rabbit rabbitmq:3-management`

### Activation du plugin MQTT
Connection à la console du conteneur
`docker exec -t -i [nom conteneur] /bin/bash` 
`rabbitmq-plugins enable rabbitmq_mqtt`

## Node-RED

### Création du conteneur

`docker run -it -p 1880:1880 --name mynodered --link some-rabbit:rabbit nodered/node-red-docker`
