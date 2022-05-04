# Maintenance du VPS

Explique comment mettre à jour et configurer adéquatement un VPS vierge (ex : mises à jour des packages, installation de Docker, organisation des fichiers, gestion des utilisateurs, …).  

## Connection aux VPS  
Ouvrir un terminal de commande et taper la commande :  
- `ssh <nom d'utilisteur>@<adresse ip>`  
  
Ensuite entrer la passphrase de votre clé ssh / le mot de passe 
  
Exemple :   
![image](https://user-images.githubusercontent.com/71312500/166817697-03e1124c-b3f8-478b-97f9-a6abc9623043.png)  
  
![image](https://user-images.githubusercontent.com/71312500/166817884-a81ccfd8-9852-4ddb-b854-424a74072344.png)  

## Mise à Jour du VPS  
  Pour mettre à jour les packages du VPS :  
  - `apt-get update `
  - `apt-get upgrade ` 
  

# Guide de déploiement 

Explique comment déployer chaque service sur un VPS vierge (idéalement : une commande docker run ou docker-compose up)   
  
## Github  
Pour ce projet, nous avons utilisé Github pour stocker et se partager les fichiers nécessaire au bon fonctionnement de notre prototype.  
Github nous a été particulièrement utile pour le déploiement de notre prototype sur les VPS.  
Grâce à l'outil Git, nous avons pu charger les fichiers sur les différents VPS et récupérer les différents Dockerfile correspondant à chaque service.  
- Commande pour récupérer les fichiers  
  - ` git clone https://github.com/TommyRiquet/Projet-Admin-II.git`
## Organisation des fichiers 
Voici un plan de l'architecture des fichiers sur notre Github
```
Projet-Admin-II/  
              ├─ DMZ/  
                 │  ├─ DNS/  
                 │  ├─ WEB/  
                 │  ├─ MAIL/  
                 │  ├─ VOIP/  
              ├─ Zone Interne/  
                 │  ├─ SOA Interne/  
                 │  ├─ Resolver/  
              ├─ Users/  
```  

## Docker  