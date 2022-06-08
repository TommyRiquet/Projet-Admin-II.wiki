# Organisation des configurations 

Les fichiers de configuration du service Mail ne sont pas encore implémenter 

Ils seraient organisés de la manière suivante : 

- Un service Postfix utilisé pour l'envoi de mails grâce au protocole SMTP.
- Un service Dovecot utilisé pour la réception des mail et leur gestion.
- Une base de données permettant le stockage des utilisateurs

Chacun de ces services serait organisé respectivement comme suite : 

- Postfix : 
  - main.cf c'est le fichier contenant les élément de base de Postfix 
  - master.cf c'est le fichier permet de configurer les différents méthode de livraison de mail
  - mysql-virtual-mailbox-domains.cf ce fichier permet à Postfix de faire des requêtes vers la DB 
  - mysql-virtual-mailbox-maps.cf ce fichier permet a Postfix de récupérer des adresses mail 

- Dovecot : 
  - dovecot.conf c'est le fichier comprenant les éléments principaux de Dovecot 
  - dovecot-sql.conf.ext c'est le fichier contenant les information pour ce connecter à la DB 
  - conf.d c'est un dossier contenant de fichier permettant de définir les protocoles utilisés, l'utilisation de SSL, les liens Dovecot -> Postfix  

- DB : 
  - user.sql c'est un fichier SQL contenant la liste des utilisateur du service mail 

# Maintenance

## Procédure pour mettre à jour le(s) logiciel(s) serveur

 - `sudo apt-get update Postfix` permet de mettre à jour Postfix
 - `sudo apt-get update Dovecot` permet de mettre à jour Dovecot

## Procédure en cas d'ajout d'un nouvel utilisateur
- Dans le fichier user.sql rajouter les lignes suivante

 - ```     
   INSERT INTO "mail"."user" ("id", "name", "pssword", "domain")
   VALUES 
   (6, exemple@woodytoys.be, PASSWORD('exemple'), woodytoys.be)
## Procédure en cas de départ d'un employé
- Dans le fichier user.sql rajouter les lignes suivante
 - ```
   DELETE FROM "mail"."user"
   WHERE name = exemple@woodytoys.be
# Troubleshooting

## Procédures et collecte d'information

En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug : 

- Vérifiez tout d'abord les logs dans le fichier /var/log  
  - /mail.info pour consulter les détail des différents messages
     - `postsuper -d queue_id` pour supprimer le message de l'id mentionner
     - `postsuper -d ALL` pour supprimer toute la file d'attente 
  - /dovecot.log pour consulter les détails de dovecot 

En fonction du service, différente commande sont à écrire : 
- tester les sous-domaines : 
  - `dig smtp.l2-7.ephec.ti.be`
  - `dig mail.l2-7.ephec-ti.be`
- tester la configuration Dovecot : 
  - `dicker exec -it <conteneur> /bin/bash`
  - `dovecot -a` 
  - `dovecot -n` permettent de vérifier les options de configuration 
- tester Postfix : 
  - `docker exec -it <conteneur> /bin/bash`
  - `netstat -ant | grep <port>` vérification de la connexion sur le port 
  - `#mailq` permet d'afficher la liste des mails en attente 
  - `/usr/bin/mailq` permet de consulter les statuts des massages 
## Erreurs fréquentes

- Mauvaise configuration du firewall qui bloque certains mails
- Vérifier que les ports utilisés pour relay et le retrait des mails soient up 
- La cache de la mailbox est plaine 





