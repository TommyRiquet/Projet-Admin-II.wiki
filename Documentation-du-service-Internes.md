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
## Erreurs fréquentes
* Le path vers le dossier partager n'est pas correct 
* Les utilisateurs et groupes n'ont pas les autorisations pour accéder au fichiers