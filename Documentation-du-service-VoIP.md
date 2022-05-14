# Organisation des configurations 

Les fichiers de configuration du service VoIP se trouvent ici [config VoIP](https://github.com/TommyRiquet/Projet-Admin-II/tree/main/DMZ/VOIP). 

Ils ont organisés de la manière suivante : 

- un fichier config avec les différentes configuration pour les fichier utilisé
- un Dockerfile permettant d'installer asterisk 

- dans le dossier config ce trouve : 
  - extensions.conf qui permet de définir des séquences lors de différent appel 
  - sip.conf ???
  - user.conf qui nous permet de donner les valeurs pour la configuration de plusieurs utilisateur du réseau
  - voicemail.conf qui permet de créer différentes boite vocales pour les utilisateurs 

# Maintenance

## Procédure pour mettre à jour asterisk : 

- `service asterisk stop` pour interrompre le service le temps de la maintenance 
- `cp <source> <destination>` pour sauvegarder une l'ancienne version dans un autre fichier 
- `apt-get update` `apt-get update asterisk` pour mettre à jour le service 
- `service asterisk start` pour relancer le service

## Procédure en cas d'ajout d'un nouvel utilisateur

- Dans le dossier user : 
  - ```
    [numero de poste ? ]
    [username] = ?
    [type] = ?
    [password] = ?
    [type de host] = ?
    [callerid] = ?
    [allowtransfer] = ? 
  - voir exemple dans le [fichier de config](https://github.com/TommyRiquet/Projet-Admin-II/blob/main/DMZ/VOIP/config/users.conf)
- Dans le dossier extensions : 
  - précisé étape par étape les différentes actions qui seront effectuer 
  - ```
    exten => 50,1,Answer (décrocher)
    exten => 50,2,Dial(SIP/<utilisateur>,<numéro de poste>) (pour mettre en relation avec un autre poste)
    ...
    exten => 50,n,Hangup (raccrocher)
  - Voir exemple dans le [fichier de config](https://github.com/TommyRiquet/Projet-Admin-II/blob/main/DMZ/VOIP/config/extensions.conf)
- Dans le dossier voicemail : 
  - Rajouter finalement la boite vocale du nouvel utilisateur 

## Procédure en cas de départ d'un employé

- Il suffit de supprimer les différentes configuration vue précédemment étant relier à cet utilisateur  
- Supprimé les différents liens et chemins relier à cet utilisateur 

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





