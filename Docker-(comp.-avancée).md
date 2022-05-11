## Docker  
L'installation de docker se fait avec les commandes suivantes :  

```
sudo apt-get remove docker docker-engine docker.io containerd runc
```  

```
sudo apt-get install ca-certificates curl gnupg lsb-release
```

```
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
```
```
 echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/debian $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null 
```
```
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-compose-plugin
```  

#### Dockerfile  
L'utilisation de Dockerfile est nécessaire pour le bon fonctionnement des container Docker.  
Quelques commandes pratiques souvent utilisé lors de l'utilisation de containers/images Docker :  
###### Commandes  
- Lancer un container Docker à partir d'une image : 
  - `docker run <tags> <image>`
- Démarrer un container Docker : 
  - `docker start <nom du container>`
- Stopper un container Docker : 
  - `docker stop <nom du container>`
- Afficher les containers disponibles : 
  - `docker ps -a`
- Supprimer un container Docker : 
  - `docker rm <nom du container>`
- Afficher les images disponibles : 
  - `docker images`
- Supprimer une image Docker : 
  - `docker rmi <nom de l'image>`
  
Template de Dockerfile : 

``` 
# Version Ubuntu
FROM ubuntu:latest

# Installer les outils 

RUN apt update -y && apt upgrade -y
RUN apt install <nom des outils>


# Récupération des fichiers dans le dossier de config
COPY config/<nom du premier fichier dans le repo> <chemin sur la machine>
COPY config/<nom du deuxième fichier dans le repo> <chemin sur la machine>
COPY config/<nom du troisième fichier dans le repo> <chemin sur la machine>

EXPOSE <port>

CMD <commande à exécuter sur le VPS>
``` 

#### Docker Compose  
L'utilisation de docker-compose facilite l'utilisation de plusieurs Dockerfile et facilite aussi la liaison entre ceux-ci.  

###### Commandes  
- Executer le docker-compose : 
  - `docker-compose up`

Template de docker-compose: 
``` 
version: '3'

services:
  <nom du service>:
    container_name: <nom du container>
    build :
      # directives permettant de pouvoir indiquer au docker-compose où chercher le dockerfile pour l'image du serveur WEB apache
      context: <file folder>
      dockerfile: <Chemin vers le Dockerfile>
    ports:
      - "<port sur le vps>:<port sur le container>"
#    networks:
#      <nom de la zone>:
#        ipv4_address: <adresse IP du container>
    links:
      - <Lien vers d'autre container>
    volumes:
      - <Chemin vers le volume>

    environment:
      MAIN_DOMAIN: ${MAIN_DOMAIN}
      MYSQL_USER: ${MYSQL_USER}
      MYSQL_PSW: ${MYSQL_PSW}
    restart: unless-stopped

networks:
  <nom du réseau>:
    ipam:
      driver: default
      config:
        - subnet: <adresse du réseau>
``` 