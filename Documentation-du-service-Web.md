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

##### En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug : 

###### Les Logs
Les logs relatifs à Apache2 se trouve dans le repertoire suivant :   
/var/log/apache2/error.log  
  
Les logs du Site Vitrine se trouvent dans le fichiers /WoodyToys_error_logs/vitrine/vitrine_errors.log  
Les logs du Site B2B se trouvent dans le fichiers /WoodyToys_error_logs/b2b/b2b_errors.log   
  
Nous avons décidé de séparer les logs des deux sites web dans deux fichiers de logs distincts pour bien dissocier les erreurs des différents sites web.   
  
###### Les Tests   

Procédure de test du site vitrine :   
Taper la commande "ping www.l2-7.ephec-ti.be" pour tester la joignabilité du site web vitrine.   
Si le service ne répond pas aux pings, le site web vitrine n'est plus joignable.  

- Procédure de test du site b2b :  
Taper la commande "ping b2b.l2-7.ephec-ti.be" pour tester la joignabilité du site web b2b.  
Si le service ne répond pas aux pings, le site web b2b n'est plus joignable.  
  
- Procédure de test 2 : Taper la commande "...." pour tester si le service répond XX à une requête YY.  Si résultat XXX : Le problème vient de <...>, sinon, le problème ailleurs.  

## Erreurs fréquentes

- Erreur de syntaxe dans la configuration => le service n'est pas accessible.
- ... 





