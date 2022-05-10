# Maintenance du VPS  

## Création des Users
- Commande en cas d'ajout d'un nouvelle utilisateur : 
  - `sudo adduser <nom de l'utilisateur> `
- Commande pour donner des privilèges à un utilisateur : 
  - `sudo usermod -aG sudo <nom de l'utilisateur>`
  
#### Liste des utilisateurs  
- Utilisateur "Tommy" : User sudo
- Utilisateur "Louis" : User Sudo
- Utilisateur "Quentin" :  User Sudo


## Connection aux VPS  
Ouvrir un terminal de commande et taper la commande :  
- `ssh <nom d'utilisteur>@<adresse ip>`  
  
Ensuite entrer la passphrase de votre clé ssh / le mot de passe 
  
Exemple :   
![image](https://user-images.githubusercontent.com/71312500/166817697-03e1124c-b3f8-478b-97f9-a6abc9623043.png)  
  
![image](https://user-images.githubusercontent.com/71312500/166817884-a81ccfd8-9852-4ddb-b854-424a74072344.png)  


## Création des clés SSH  

- Création des clés SSH : `ssh-keygen`  
![image](https://user-images.githubusercontent.com/71312500/167467468-0f095c79-dbc5-497a-b796-89599dff2f10.png)

- Copie de la clé sur le server : `ssh-copy-id -i ~/.ssh/<nom de la clé> <User>@<adresse IP du VPS>`




## Mise à Jour du VPS  
  Pour mettre à jour les packages du VPS :  
  - `apt-get update `
  - `apt-get upgrade ` 
  

# Guide de déploiement 
  
## Github  
Pour ce projet, nous avons utilisé Github pour stocker et se partager les fichiers nécessaire au bon fonctionnement de notre prototype.  
Github nous a été particulièrement utile pour le déploiement de notre prototype sur les VPS.  
Grâce à l'outil Git, nous avons pu charger les fichiers sur les différents VPS et récupérer les différents Dockerfile correspondant à chaque service.  
- Commande pour récupérer les fichiers  
  - ` git clone https://github.com/TommyRiquet/Projet-Admin-II.git`
## Organisation des fichiers 
Nous avons décidé de diviser notre prototype en 3 parties, qui représentent chacun une zone différentes ; la `DMZ`, la `Zone Interne` et les `Users`. Chaque zone contient des sous-répertoires qui correspondent aux différents services déployés dans la zone en question. Et chaque sous-répertoire contient les fichiers de configuration des services, ainsi qu'un Dockerfile nécessaire au bon fonctionnement du container Docker.   
  
Voici un plan de l'architecture des fichiers sur notre Github :
```
Projet-Admin-II/  
              ├─ DMZ/  
                 │  ├─ DNS/  
                 │  ├─ WEB/  
                 │  ├─ MAIL/  
                 │  ├─ VOIP/  
                 │  ├─ docker-compose.yml  
              ├─ Zone Interne/  
                 │  ├─ SOA Interne/  
                 │  ├─ Resolver/  
                 │  ├─ File Server/  
                 │  ├─ docker-compose.yml   
              ├─ Users/  
                 │  ├─ Dockerfile  
```  

### Exemple de déploiement  

#### Déploiement d'un service DNS  
- Cloner le repo Github : `git clone https://github.com/TommyRiquet/Projet-Admin-II.git`  
- Installer docker : Voir installation Docker   
- Se rendre dans le dossier correspondant au service que l'on veut lancer : `cd /Projet-Admin-II/DMZ/DNS`  
- Build l'image : `docker build . -t dns`  
- Lancer le container : `docker run --name dns-container -d -p 53:53/tcp -p 53:53/udp dns`  


## Analyse du fonctionnement du groupe  
Nous utilisons un serveur Discord pour la communication et les réunions.  
Après avoir diviser le travail entre nous, nous savions  ce que nous devions faire et donc le nombre de réunion est tombé à 0.  
Cette technique n'est pas optimale car nous n'avancions pas en groupe , et donc certains devaient attendre d'autres et donc perdre du temps.  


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
