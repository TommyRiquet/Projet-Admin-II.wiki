# Organisation des configurations 

Les fichiers de configuration du service "Service interne" se trouvent [ici](https://github.com/TommyRiquet/Projet-Admin-II/tree/main/service%20interne). 

Ils sont organisés de la manière suivante : 

- Les records internes sont définis dans le fichier ./SOA interne/db.internl2-7.ephec-ti.be
- Les fichiers de configuration de SMB ./service interne/server file/smb.conf


# DNS (SOA et resolver)
# Maintenance
## Procédure pour mettre à jour le(s) logiciel(s) serveur
### via docker :
 * recréer l'image et relancer le service

### hors de docker :
 * mettre à jour le package de Bind avec la commande :`sudo apt update && sudo apt upgrade bind9`
 * redémarrer le service avec la commande :`sudo service bind9 restart`

### Procédure d'ajout de Ressource Record 

* Il faut ajouter le record dans le fichier de zone (service interne/SOA interne/db.internl2-7.ephec-ti.be)
* `www IN A 192.168.3.3` Le `IN` spécifiant le type d'enregistrement DNS. Le A spécifie que le Ressource Record pointe vers une adresse IPv4 qui est celle spécifiée juste après.


# Troubleshooting

## Procédures et collecte d'information

En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug : 

* `dig` permet de faire une requête à un résolveur DNS afin de voir si il répond
* `curl` permet d'aller rechercher l'html d'un site en fonction de l'IP ou de son URL
* `nmap` permet de vérifier quels ports sont ouverts

## Erreurs fréquentes

* Oublier de rendre visible le service , une erreur sera "connection timed out"
  Pour résoudre cela il suffit de faire écouter Bind sur le port 53 en ajoutant cette ligne a la configuration : `listen-on port 53 { any; };`


# Samba:
# Maintenance
## Procédure pour mettre à jour le(s) logiciel(s) serveur
### via docker :
 * recréer l'image et relancer le service

### hors de docker :
 * mettre à jour le package de samba avec la commande :`sudo apt update && sudo apt upgrade samba`
 * redémarrer le service avec la commande :`sudo service samba restart`

# Troubleshooting
## Collecte d'information.
Samba ne collecte par default pas de log mais ces derniérs peuvent être activé dans le fichier de configuration et ce trouve par default dans le fichier `/var/log/samba/`   
Pour configurer les logs il faut ajouter ceci au fichier de configuration smb.conf:
`log level = 3
log file = /var/log/samba/log.%m
max log size = 50`   
`log level` indique le niveau d'erreur et sur quel classe les logs enregistrent.    
`log file` indique l'emplacement des fichiers de logs generer par samba. Lors d'une connection samba generera un fichier de log par poste utilisateur en fonction du log level demander.    
`max log size` indique en Ko la taile maximale des fichiers de logs.

## Erreurs fréquentes
* Si lorsque le clien ce connecte au partage de fichier samba la connection échoue cela est probalement du a un path vers le dossier passager erroné. Ce path défini le nom du partage et si il n'est pas correct la connection ne peu se faire.    
Pour corriger ce probleme il suffit simplement de vérifier que le chemin vers le dossier partager est correct dans les fichier de configuration et lors de la connection.
 
* Si une fois la connection établie il est imposible de naviger, lire,écrire ou exécuter les ficher et les dossier dans le partage, il est fort probable que les utilisateurs et groupes n'ai pas les autorisations suffisante pour accéder au fichiers dans le filesystem.   
Pour determiner si un utilisateur peu accedé a un dossier ou un ficher samba lit les droits de cet utilisateur dirrectement dans le filesystme linux. 
Il suffit  de modifier les droits d'accès au dossier/fichier voulu affin de permettre l'accès à l'utilisateur. 