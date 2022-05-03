# Organisation des configurations 

Les fichiers de configuration du service Web se trouvent [ici](https://github.com/TommyRiquet/Projet-Admin-II/tree/main/DMZ/WEB).   
![image](https://user-images.githubusercontent.com/71312500/165726131-961e49b3-1514-4962-89e1-7e27f1b42670.png)  
  
Ils sont organisés de la manière suivante : 

- Les fichiers relatifs à la base de données sont définis dans le répertoire DB
- Le fichier de configuration d'Apache2 se trouve dans config/apache2.conf
- Les VirtualHost des différents site se trouve dans config/sites-available
- Les fichiers du site web vitrine se trouve dans www/WoodyToys/vitrine
- Les fichiers du site web dynamique se trouve dans www/WoodyToys/b2b

# Maintenance

## Procédure pour mettre à jour le(s) logiciel(s) serveur

#### Apache
- Vérifier la version actuelle d'apache : `apache2 -v`  
- Arrêter le service Apache2 : `apache2ctl stop`  
- Faire une copy du fichier de configuration d'Apache2 : cp /etc/apache2/apache2.conf /etc/apache2/apache2.conf.bak
- Mettre à jour le gestionnaire de package : `apt-get update apache2` et `apt-get upgrade apache2`  
- Exécuter la commande d'installation du gestionnaire de package : `apt-get install apache2` 
- Redémarrer le service Apache2 : `apache2ctl start` 
- Revérifier la version : `apache2 -v` 
  
#### PHP  
- a2dismod php(old version)  
- a2enmod php(last version)  
  
## Procédure en cas d'ajout d'une nouvelle page web
  
- Arrêter le service Apache2 : `apache2ctl stop`
- Se rendre dans les fichiers correspondants au site web que l'on veut modifier ([Voir Organisation des configurations](https://github.com/TommyRiquet/Projet-Admin-II/wiki/Documentation-du-service-Web#organisation-des-configurations)) 
- Ajouter la page web dans les fichiers du site web (b2b/vitrine) 
- Redémarrer le service Apache2 : `apache2ctl start` 
  
  
# Troubleshooting

## Procédures et collecte d'information

En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug : 

##### Les Logs
Les logs relatifs à Apache2 se trouve dans le repertoire suivant :   
/var/log/apache2/error.log  
  
Les logs du Site Vitrine se trouvent dans le fichiers /WoodyToys/vitrine/vitrine_errors.log  
Les logs du Site B2B se trouvent dans le fichiers /WoodyToys/b2b/b2b_errors.log   
  
Nous avons décidé de séparer les logs des deux sites web dans deux fichiers de logs distincts pour bien dissocier les erreurs des différents sites web.   
  
##### Les Tests   

**_Procédure de test du site vitrine_**   
- Taper la commande "ping www.l2-7.ephec-ti.be" pour tester la joignabilité du site web vitrine.   
Si le service ne répond pas aux pings, le site web vitrine n'est plus joignable.  
- Taper la commande "curl www.l2-7.ephec-ti.be" pour vérifier les fichiers du site web vitrine.   
Si le service ne renvoie pas le code HTML de la page Index, le problème peut être dans le VirtualHost (config/sites-available/WoodyToys-vitrine.conf).  

**_Procédure de test du site b2b_**  
- Taper la commande "ping b2b.l2-7.ephec-ti.be" pour tester la joignabilité du site web b2b.  
Si le service ne répond pas aux pings, le site web b2b n'est plus joignable.  
- Taper la commande "curl b2b.l2-7.ephec-ti.be" pour vérifier les fichiers du site web vitrine.   
Si le service ne renvoie pas le code HTML de la page Index, le problème peut être dans le VirtualHost (config/sites-available/WoodyToys-B2B.conf). 

## Erreurs fréquentes

- Droit insuffisant pour accéder aux fichiers => La page ne s'affiche pas et le serveur renvoie une erreur 403.  
  - Modifier les permissions des fichiers avec "chmod".
- Fichier "index.html" manquant ou inaccessible => La page ne s'affiche pas et le serveur renvoie une erreur 404.  
  - Créer le fichier "index.html" ou modifier la directive DirectoryIndex pour afficher une page par défaut. 
- Port 80 déjà utilisé par un autre processus => Le serveur ne veut pas se lancer.  
  - Identifier le processus qui utilise le port 80 et le couper/changer son port.  
  - Changer le port utilisé par Apache dans les VirtualHosts.  
- Les fichiers de logs ne sont pas crées auparavant => Le serveur Apache ne se lance pas.  
  - Créer les fichiers de logs dans les répertoires correspondant aux sites web.




