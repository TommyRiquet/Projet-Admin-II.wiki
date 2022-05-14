# Analyse du service Mail

## Besoins techniques 

Sur base du cahier de charges, le client aurait besoin d'une infrastructure mail. L'infrastructure doit pouvoir supporter :
* un serveur utilisant un protocole SMTP pour l'envoi de mail
* un serveur utilisant un protocole IMAP ou POP pour la consultation et le téléchargement de ses mails 

Le client souhaite utiliser un nom de domaine particulier pour les adresses mail de son entreprise de type @woodytoys.be.

Le serveur mail sera placer en DMZ, car c'est un service assez sensible aux attaques externe et que le but de cette zone est de protéger les services les plus fragiles. 

## Identification et comparaison des solutions possibles

### SMTP 

- A. Sendmail: C'est un service open source classique de MTA qui sait supporter plusieurs sortes de transfert de mails, il est flexible et facile à configurer, mais il devient de plus en plus rare et est assez lent avec une maintenance difficile.
- B. Postfix: Ce MTA ce place comme alternative a sendmail, Postfix est plus rapide, facile à utiliser et sécurisé, il peut ressembler a sendmail, mais reste malgré tout très différent¹. Plusieurs systèmes Unix l'utilisent par défaut tel que Mac OS X ou d'autre distributions GNU/Linux. Il gère la majorité des cas d'utilisation professionnelle et permet d'éviter les spams.⁴
- C. Exim: Il est configurable à souhaits et possède des fonctionnalités qui ne se trouvent sur aucun autre MTA. Par contre, il suit le modèle ou un seul programme gère toutes les fonctionnalités du MTA, ce qui peut être considéré comme non sécuriser à cause du manque de séparation, mais qui permet une configuration flexible.¹

### POP/IMAP 

- Dovecot avec soit : 
   - POP qui vient télécharger les mails en local sur le poste de travail 
   - IMAP qui synchronise en permanence votre poste de travail et le serveur contenant les mails

    Dovecot étants un serveur POP/IMAP destiné à la gestion et a la récupération de mail sur les systèmes Linux et axer sur la sécurité. Il utilise pour sa configuration les formats mail mbox et Maildir.³

### Comparatif 
| Solution | open source | Supporter sur | Protocole | Avantage | Inconvénient | Sécurité |
|---   |---   |---   |---   |---   |---   |---   |
| Exim |  oui | -Unix<br>-Windows<br>⁵ | SMTP | - configuration flexible<br>¹ | - considérer comme peu sécuriser | - antispam<br>⁵ |
| Postfix | oui | -Unix<br>-MacOS<br>-Linux<br>-etc<br>⁴ | SMTP<br>-SSL<br>-TLS<br>⁶ |- beaucoup de paramètre<br> - grande capacité sur les files d'attente <br>- compatible Dovecot<br>-grosse documentation<br>¹ ² | - difficulté de configuration en fonction de la machine client | - architecture sécuriser<br> - antispam possible à installé<br>⁴ |
| Sendmail | oui | -Unix | -SMTP |-portable<br> - flexible<br>¹ ² | - difficile à personnaliser <br>- sécurité critiquée<br> - lenteur et maintenance difficile | - sécurité inadéquate |

## Choix et justification d'une solution

### Postfix : 
Ce service possède de base une bonne sécurité, mais possède la capacité d'ajouter des modules qui pourraient nous intéresser, par exemple un anti-spam est installé de base. De plus, la communication entre Postfixet Dovecot est plutôt simple, car ces deux services sont fait pour marcher avec l'autre.

### Dovecot : 
Dovecot avec un protocole IMAP permet une bonne fiabilité du service, et possède une faculté de résoudre certains problèmes automatiquement, c'est-à-dire qu'il est capable de chercher et de résoudre seul les problèmes qu'il trouvera. Il possède une sécurité standard et une migration facile déjà intégrée avec la possibilité d'y rajouter des extensions. Grace à sa capacité autoréparante et une possibilité d'ajout d'extensions, ça en fait une bonne solution pour nos besoins. 

## Liste des tâches

- [x] Installation du serveur SMTP avec Postfix
- [x] Installation du serveur POP/IMAP avec Dovecot
- [x] Définition du nom de domaine
- [x] Attribution des adresses mail aux employés
- [x] Stocker les identifiants des employés dans une base de données Mysql
- [x] Les boites mails sont consultables depuis le serveur, l'entreprise et l'extérieur
- [x] On peut envoyer un mail depuis l'entreprise vers n'importe ou et inversément

## Source 
#### ¹MAILTRAP, _postfix sendmail exim_, [en ligne], https://mailtrap.io/blog/postfix-sendmail-exim/#:~:text=Sendmail%20is%20a%20poor%20competitor,handles%20queuing%20better%20and%20faster, Zakhar Yung, (consulter le 27/04/2022)  
#### ²LINUXHINT, _postfix vs sendmail_, [en ligne], https://linuxhint.com/postfix_vs_sendmail/, Karim Buzdar, (consulter le 27/04/2022)
#### ³WIKIPEDIA, _Dovecot_, [en ligne], https://fr.wikipedia.org/w/index.php?title=Dovecot&oldid=179241892, (consulter le 27/04/2022)  
#### ⁴WIKIPEDIA, _Postfix_, [en ligne], https://fr.wikipedia.org/w/index.php?title=Postfix&oldid=193067295, (consulter le 27/04/2022)  
#### ⁵WIKIPEDIA, _exim_, [en ligne], https://fr.wikipedia.org/w/index.php?title=Exim&oldid=192718010, (consulter le 27/04/2022)   
#### ⁶ALSACREATIONS, _Postfix_, [en ligne], https://www.alsacreations.com/tuto/lire/614-Serveur-mail-Postfix.html#:~:text=Postfix%20est%20le%20serveur%20SMTP,sécurité%2C%20tout%20en%20étant%20extensible., Rodolphe, version 2012, (consulter le 27/04/2022)
