# Organisation des configurations 

Les fichiers de configuration du service DNS se trouvent ici ([fichiers de config](https://github.com/TommyRiquet/Projet-Admin-II/tree/main/DMZ/DNS/config)). 

Ils sont organisés de la manière suivante : 

- Le service principal est configuré dans le fichier DNS/config/named.conf
- les records sont définis dans le fichier DNS/conf/db.l2-7.ephec-ti.be

# Maintenance

## Procédure pour mettre à jour le(s) logiciel(s) serveur
### via docker :
 * recréer l'image et relancer le service

### hors de docker :
 * mettre à jour le package de bind avec la commande :`sudo apt update && sudo apt upgrade bind9`
 * redémarrer le service avec la commande :`sudo service bind9 restart`


## Procédure en cas d'ajout d'un record
### via docker :
  ajouter le record dans le fichier DNS/conf/db.l2-7.ephec-ti.be et recrée l'image puis relancer le container 
### hors de docker :
 * ajouter le record dans le fichier /etc/bind/db.l2-7.ephec-ti.be 
 * redémarrer le service avec la commande :`sudo service bind9 restart`

# Troubleshooting

## Procédures et collecte d'information

En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug : 

- Procédure de test 1 : `nslookup <nom de domaine>`  

![image](https://user-images.githubusercontent.com/62942458/172429519-b5f6afdc-467c-494c-8927-f4922f0ad779.png)  
l'adresse renvoyée doit correspondre à l'adresse publique du DNS

- Procédure de test 2 : `dig [server] [name] [type]`  

![image](https://user-images.githubusercontent.com/62942458/172430543-9b38fae0-9439-40e3-93c6-8d899d7a2f1b.png)  
L'adresse renvoyée doit correspondre à celle du serveur.  Si elle ne correspond pas le record est probablement mauvais. 
Si il n'y a pas de réponse le serveur n'est alors pas joignable.

## Erreurs fréquentes

- Oubli de la configuration des ports UDP => le service n'est pas joignable  
  `ufw status` vérifier l'état du firewall . Le port 53 doit être ouvert en TCP et UDP 
- Mauvais mapping de port à l'exécution du container  => le service n'est pas joignable  
  `docker ps` => doit afficher que le port 53 du container est mappé au port 53 de l'hôte






