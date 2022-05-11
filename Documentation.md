# Maintenance du VPS  

## Création des Users
- Commande en cas d'ajout d'un nouvelle utilisateur : 
  - `sudo adduser <nom de l'utilisateur> `
- Commande pour donner des privilèges à un utilisateur : 
  - `sudo usermod -aG sudo <nom de l'utilisateur>`
  
#### Liste des utilisateurs  
- Utilisateur Root 
- Utilisateur "Tommy" : User avec des privilèges sudo
- Utilisateur "Louis" : User avec des privilèges Sudo
- Utilisateur "Quentin" :  User avec des privilèges Sudo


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
- Installer docker sur le vps : [Voir installation Docker ](https://github.com/TommyRiquet/Projet-Admin-II/wiki/Docker-(comp.-avanc%C3%A9e))
- Se rendre dans le dossier correspondant au service que l'on veut lancer : `cd /Projet-Admin-II/DMZ/DNS`  
- Build l'image : `docker build . -t dns`  
- Lancer le container : `docker run --name dns-container -d -p 53:53/tcp -p 53:53/udp dns`  
- Vérifier que le container est lancé : `docker ps -a`
- Vérifier que le DNS fonctionne : [Voir config DNS ](https://github.com/TommyRiquet/Projet-Admin-II/wiki/Etat-des-configurations-du-service-DNS)

## Analyse du fonctionnement du groupe  
Nous avons décidé d'utiliser un serveur Discord pour la communication en rapport avec ce projet car nous sommes tous les trois habitués à utiliser ce logiciel .  

- Point(s) fort(s) :  
   - Bonne division des tâches à effectuer  
   - Informations centralisés en un seul point (serveur discord)  

- Point(s) faible(s) :
   - Pas de Réunion  
   - Pas de cohésion de groupe  


## Docker  
Nous avons utiliser Docker pour l'efficacité des containers ([Voir Docker](https://github.com/TommyRiquet/Projet-Admin-II/wiki/Docker-(comp.-avanc%C3%A9e))) 