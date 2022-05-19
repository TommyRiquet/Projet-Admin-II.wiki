# Organisation des configurations 

Les fichiers de configuration du service Mail ne sont pas encore implémenter 

Ils seraient organisés de la manière suivante : 

- Un service Postfix utilisé pour l'envoi de mails grâce au protocole SMTP.
- Un service Dovecot utilisé pour la réception des mail et leur gestion.
- Une base de données permettant le stockage des utilisateurs

Chacun de ces services serait organisé respectivement comme suite : 

- Postfix : 
  - main.cf c'est le fichier contenant les élément de base de Postfix 
  - master.cf 
  - mysql-virtual-alias-maps.cf
  - mysql-virtual-email2email.cf  
  - mysql-virtual-mailbox-domains.cf     
  - mysql-virtual-mailbox-maps.cf

- Dovecot : 
  - dovecot.conf
  - dovecot-sql.conf.ext
  - conf.d

- DB : 
  - user.sql

# Maintenance

## Procédure pour mettre à jour le(s) logiciel(s) serveur

 - `sudo apt-get update Postfix` permet de mettre à jour Postfix
 - `sudo apt-get update Dovecot` permet de mettre à jour Dovecot

## Procédure en cas d'ajout d'un nouvel utilisateur

 - ```     
   INSERT INTO "mail"."user" ("id", "name", "pssword", "domain")
   VALUES 
   (6, exemple@woodytoys.be, PASSWORD('exemple'), woodytoys.be)
## Procédure en cas de départ d'un employé

 - ```
   DELETE FROM "mail"."user"
   WHERE name = exemple@woodytoys.be
# Troubleshooting

## Procédures et collecte d'information

En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug : 

- Vérifiez tout d'abord les logs dans le fichier /var/log
En fonction du service, différente commande sont à écrire : 
- tester les sous-domaines : 
  - `dig smtp.l2-7.ephec.ti.be`
  - `dig mail.l2-7.ephec-ti.be`
- tester la configuration Dovecot : 
  - `dicker exec -it <conteneur> /bin/bash`
  - `dovecot -a`
  - `dovecot -n`
- tester Postfix : 
  - `docker exec -it <conteneur> /bin/bash`
  - `#mailq`
- tester SMTP : 
  - `docker exec -it <conteneur> /bin/bash`
  - `netstat -ant | grep <port>`

## Erreurs fréquentes

- Mauvaise configuration du firewall qui bloque certains mails
- Vérifier que les ports utilisés pour relay et le retrait des mails soient up 
- La cache de la mailbox est plaine 





