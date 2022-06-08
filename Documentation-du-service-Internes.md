# Organisation des configurations 

Les fichiers de configuration du service "Service interne" se trouvent [ici](https://github.com/TommyRiquet/Projet-Admin-II/tree/main/service%20interne). 

Ils sont organisés de la manière suivante : 

- Les records interne sont définis dans le fichier ./SOA interne/db.internl2-7.ephec-ti.be

# Maintenance

## Procédure pour mettre à jour le(s) logiciel(s) serveur
### via docker :
 * recréer l'image et relancer le service

### hors de docker :
 * mettre à jour le package de bind avec la commande :`sudo apt update && sudo apt upgrade bind9`
 * redémarrer le service avec la commande :`sudo service bind9 restart`

# Troubleshooting

## Procédures et collecte d'information

En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug : 

voir documentation DNS 

## Erreurs fréquentes

voir documentation DNS 





