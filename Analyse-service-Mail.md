# Analyse du service Mail

## Besoins techniques 

Sur base du cahier des charges, on en déduit que le client voudrait fournir a tout ses employés un adresse mail au format spécifique  nom.prenom@woodytoys.be. Il souhaite également des adresse générique qui redirige vers certain domaine de l'entreprise telle que contact@woodytoys.be qui redirige vers le secrétariat et b2b@woodytoys.be qui redirige vers les commerciaux.

### demande particulière 

- Les employés doivent posséder un client mail classique et non un webmail pour pouvoir envoyer et consulter les mail dans l'entreprise.
- Les adresses mail doivent être accessible a tout moment et a n'importe quel endroit 

## Identification et comparaison des solutions possibles

### SMTP 

- A. Sendmail: C'est un service opensource classique de MTA qui sait supporter plusieurs sorte de transfert de mail, il est flexible et facile a configurer mais il devient de plus en plus rare et est assez lent avec une maintenance difficile.
- B. Postfix: Ce MTA ce place comme alternative a sendmail, Postfix est plus rapide, facile a utilisé et sécurisé, il peut ressembler a sendmail mais reste malgré tout très différent. Plusieurs système Unix l'utilise par défaut tel que Mac OS X ou d'autre distributions GNU/Linux. Il gère la majorité des cas d'utilisation professionnelle et permet d'éviter les spams.
- C. Exim: Il est configurable a souhaits et possède des fonctionnalités qui ne ce trouve sur aucun autre MTA. Par contre il suit le modèle ou un seul programme gère toutes les fonctionnalité du MTA, ce qui peut être considérer comme non sécuriser a cause du manque de séparation mais qui permet un configuration flexible.

### POP/IMAP 

- Dovecot: Serveur POP/IMAP destiné a la gestion et a la récupération de mail sur les système Linux et axer sur la sécurité. Il utilise pour ca configuration les formats mail mbox et Maildir.

### Comparatif 
| Solution | Avantage | Inconvénient | Sécurité |
|---|---|---|---|
| Exim| - configuration flexible | - considérer comme peu sécuriser | - antispam |
| Postfix | - compatible sendmail - beaucoup de paramètre - grande capacité sur les files d'attente - compatible Dovecot | - difficulté de configuration en fonction de la machine client | - architecture sécuriser - antispam possible à installé |
| Sendmail | -portable - flexible | - difficile à personnaliser - sécurité critiqué - lenteur et maintenance difficile | - sécurité inadéquate |

## Choix et justification d'une solution

### Postfix : 
Ce service est assez complet, il a une architecture orienté sécurité et permet l'ajout d'un antispam. De plus, la communauté autour de ce service est très active et la documentation est bien fournie. Postfix sera associer a Dovecot pour la réception et la gestion des mails avec POP/IMAP car Dovecot est le meilleur sereur pour ca et possède également une forte documentation.

## Liste des tâches

- [x] Installation du serveur SMTP avec Postfix
- [x] Installation du serveur POP/IMAP avec Dovecot
- [x] Définition du nom de domaine
- [x] Attribution des adresses mail aux employés
- [x] Stocker les identifiants des employés dans la base de données
- [x] Les boites mails sont consultables depuis le serveur, l'entreprise et l'extérieur
- [x] On peut envoyer un mail depuis l'entreprise vers n'importe ou et inversément

## Source 
https://mailtrap.io/blog/postfix-sendmail-exim/#:~:text=Sendmail%20is%20a%20poor%20competitor,handles%20queuing%20better%20and%20faster  
https://linuxhint.com/postfix_vs_sendmail/  
https://fr.wikipedia.org/wiki/Dovecot  
https://fr.wikipedia.org/wiki/Postfix  
