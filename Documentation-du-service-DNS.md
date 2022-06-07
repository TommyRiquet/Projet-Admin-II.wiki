# Organisation des configurations 

Les fichiers de configuration du service DNS se trouvent ici ([fichiers de config](https://github.com/TommyRiquet/Projet-Admin-II/tree/main/DMZ/DNS/config)). 

Ils ont organisés de la manière suivante : 

- Le service principal est configuré dans le fichier DNS/config/named.conf
- les record sont defini dans le fichier DNS/conf/db.l2-7.ephec-ti.be

# Maintenance

## Procédure pour mettre à jour le(s) logiciel(s) serveur
### via docker :
 * recrée l'image et relancer le service

### hors de docker :
 * mettre a jour le package de bind avec la commande :`sudo apt update && sudo apt upgrade bind9`
 * redemarer le service avec la commande :`sudo service bind9 restart`


## Procédure en cas d'ajout d'un record
### via docker :
  ajouter le record dans le fichier DNS/conf/db.l2-7.ephec-ti.be et recrée l'image puis relancer le container 
### hors de docker :
 * ajouter le record dans le fichier /etc/bind/db.l2-7.ephec-ti.be 
 * redemarer le service avec la commande :`sudo service bind9 restart`

# Troubleshooting

## Procédures et collecte d'information

En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug : 

- Procédure de test 1 : nslookup <nom de domaine>
![image](https://user-images.githubusercontent.com/62942458/172429519-b5f6afdc-467c-494c-8927-f4922f0ad779.png)

- Procédure de test 2 : dig [server] [name] [type]

## Erreurs fréquentes

- Oubli de la configuration des ports UDP => le service n'est pas joignable
- Mauvais mapping de port a l'execution du container  => le service n'est pas joignable





