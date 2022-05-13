# Organisation des configurations 

Les fichiers de configuration du service Mail ne sont pas encore implémenter 

Ils seraient organisés de la manière suivante : 

- un service Postfix utilisé pour l'envoie de mail grâce au protocole SMTP.
- un service Dovecot utilisé pour la réception des mail et leur gestion.
- une base de données permettant le stockage des utilisateur 

Chacun de ces services serait organiser respectivement comme suite : 

- Postfix : 
  - main.cf 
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

 - `sudo apt-get update Postfix` permet de mettre a jour Postfix
 - `sudo apt-get update Dovecot` permet de mettre a jour Dovecot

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
En fonction du service, différente commende sont a écrire : 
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

- Mauvaise configuration du firewall qui bloque certain mail
- Vérifier que les ports utiliser pour relay et le retrait des mails soient up 
- La cache de la mail box est plaine 





