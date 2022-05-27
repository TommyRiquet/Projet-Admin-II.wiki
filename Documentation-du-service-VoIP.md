# Organisation des configurations 

Les fichiers de configuration du service VoIP se trouvent ici [config VoIP](https://github.com/TommyRiquet/Projet-Admin-II/tree/main/DMZ/VOIP). 

Ils sont organisés de la manière suivante : 

- un dossier config avec les différentes configurations pour les fichiers utilisé
- un Dockerfile permettant d'installer asterisk 

- dans le dossier config se trouve : 
  - extensions.conf qui permet de définir des séquences lors de différents appels 
  - sip.conf qui permet de préciser le port d'écoute ainsi que les adresses utiles aux utilisateurs
  - user.conf qui nous permet de donner les valeurs pour la configuration de plusieurs utilisateurs du réseau
  - voicemail.conf qui permet de créer différentes boites vocales pour les utilisateurs 

# Maintenance

## Procédure pour mettre à jour asterisk : 

- `service asterisk stop` pour interrompre le service le temps de la maintenance 
- `cp <source> <destination>` pour sauvegarder une l'ancienne version dans un autre fichier 
- `apt-get update` `apt-get update asterisk` pour mettre à jour le service 
- `service asterisk start` pour relancer le service

## Procédure en cas d'ajout d'un nouvel utilisateur

- Dans le fichier user : 
  - ```
    [numero de poste]
    username = <name>
    type = <type>			     
    host = <type>			
    dtmfmode = rfc2833		 
    disallow = all			  
    allow = ulaw			      
    secret = <psw>		  
    context = <context-user>     
    transfer = yes
    mailbox = <numero>
  - voir exemple dans le [fichier de config](https://github.com/TommyRiquet/Projet-Admin-II/blob/main/DMZ/VOIP/config/users.conf)
- Dans le fichier extensions : 
  - précisé étape par étape les différentes actions qui seront effectuer 
  - ```
    exten => 50,1,Answer (décrocher)
    exten => 50,2,Dial(SIP/<utilisateur>,<numéro de poste>) (pour mettre en relation avec un autre poste)
    ...
    exten => 50,n,Hangup (raccrocher)
  - Voir exemple dans le [fichier de config](https://github.com/TommyRiquet/Projet-Admin-II/blob/main/DMZ/VOIP/config/extensions.conf)
- Dans le fichier voicemail : 
  - Rajouter finalement la boite vocale du nouvel utilisateur dans le fichier voicemail.conf à la suite des autres utilisateur
  - `<numero de post> => <mots de passe>, <nom de la zone>`
## Procédure en cas de départ d'un employé

- Dans le fichier user.conf, cherchez l'utilisateur aillant quitté l'entreprise et enlever les différentes lignes de configuration correspondant au poste de l'employé.
- Dans le fichier voicemail.conf, supprimez la boite vocal de l'employé et vérifier bien que dans le dossier '/var/spool/asterisk/voicemail/<zone de travail>/<numero de post>' en accord avec le RGPD 
- Dans le fichier extensions.conf, enlevez toute les routes vers et venant du poste de l'employé parti 

# Troubleshooting

## Procédures et collecte d'information

En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug : 

### Vérifier les différents logs 
- `/var/log/asterisk` pour consulter les log généraux
- `/var/log/asterisk/cdr-csv` pour les logs des erreurs rencontré   

### Vérifier les utilisateur connecté 
- Pour obtenir la liste des utilisateurs connecté utilisez : 
- `asterisk -rx 'sip show peers'`
- Cette commande renvoie un tableau avec une liste des employé connecté avec les information tel que 
   - son poste 
   - son adresse IP 
   - son état 
   - la latence 
- on peut également préciser si on veut un utilisateur particulier : `sip show peers <compte SIP>`

### Inspecter les communication en cours 
- On peut voir les appels en cours grâce à 
- `asterisk -rx 'core show channels'`
- On obtient donc des information tel que 
   - Qui appel qui 
   - Combien de personne sont occupé en appel 
   - Combien d'appel sont en cours 
   - Combien d'appel on été fait depuis le début 
- On peut spécifier un channel spécifique avec `core show channel <adresse du channel(voir commande globale)>`

### La perte de paquet 
- `asterisk -rx 'sip show channelstats'`
- On peut voir grâce à cette commande, le nombre de paquet envoyer et reçu. On obtient ainsi le taux de perte de nos paquet lors de l'appel

## Erreurs fréquentes

- Mauvaise ouverture du port 5060 => il faut ouvrir le port 5060 en tcp et udp lors de la création du container 
- Problème de conflit d'adressage dans les adresses SIP utilisateurs => enlever les adresses non utilisé dans les softphone de l'entreprise pour éviter les conflits 






