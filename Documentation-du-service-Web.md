# Organisation des configurations 

Les fichiers de configuration du service Web se trouvent [ici](https://github.com/TommyRiquet/Projet-Admin-II/tree/main/DMZ/WEB). 

Ils sont organisés de la manière suivante : 

- Les fichiers relatifs à la base de données sont définis dans le répertoire DB
- Le fichier de configuration d'Apache2 se trouve dans config/apache2.conf
- Les VirtualHost des différents site se trouve dans config/sites-available
- Les fichiers du site web vitrine se trouve dans www/WoodyToys/vitrine
- Les fichiers du site web dynamique se trouve dans www/WoodyToys/b2b

# Maintenance

## Procédure pour mettre à jour le(s) logiciel(s) serveur

<Liste des commandes avec explication de chaque étape>

## Procédure en cas d'ajout d'un nouvel utilisateur

<Liste des commandes avec explication de chaque étape>

## Procédure en cas de départ d'un employé

<Liste des commandes avec explication de chaque étape>

## Procédure en cas d'ajout d'une nouvelle page web

<Liste des commandes avec explication de chaque étape>

# Troubleshooting

## Procédures et collecte d'information

En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug : 

- Logs : Fichiers /X/Y/logs.log
- Procédure de test 1 : Taper la commande "...." pour tester la joignabilité du service.  Si résultat XXX : Le problème vient de <...>, sinon, le problème ailleurs.  
- Procédure de test 2 : Taper la commande "...." pour tester si le service répond XX à une requête YY.  Si résultat XXX : Le problème vient de <...>, sinon, le problème ailleurs.  

## Erreurs fréquentes

- Oubli de la configuration des ports UDP => le service n'est pas joignable
- Permissions incorrectes sur le fichier XXX  => La page demandée ne s'affiche pas
- ... 





