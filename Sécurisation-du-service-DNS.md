## Identification des risques  
* DoS/DDoS ou "attaque par dénis de service" : c'est le fait de surcharger un server en envoyer une surcharge du nombre de requête  
  * Le but : empêcher l'accès aux utilisateur
* Spoofing et cache poisoning : l'objectif est de rediriger un utilisateur vers un site frauduleux et/ou malveillant. Ce sont les faiblesse du protocole DNS et son implémentation dans les servers de nom de domaine qui sont utiliser pour cette attaque.
  * Les buts : 
     * Rediriger les utilisateur sur des page frauduleuse 
     * la récupération des données personnel de l'utilisateur 

##  Contre-mesures contrant les risques identifiés
* assurer la redondance en cas de server infecter
* utiliser une version mise a jour du logiciel DNS sur les différents server 
* surveiller régulièrement l'état des différents server ainsi que leurs configuration 
* mettre en place un DNSSEC
* configurer le DNS pour qu'il ne face pas confiance aux autre DNS 
* réduire la cache 
* limiter les requêtes récursives

##  Choix des contre-mesures et justification.
* mettre a jour Bind9 : 
  * `sudo apt-get update;`
  * `sudo apt-get upgrade -y;`
  * `sudo apt-get install bind9 bind9-doc dnsutils;`

* configurer DNSSEC : 
  * commencer par initialiser l'utilisation du DNSSEC dans named.conf.options :
     * `dnssec-enable yes;`
     * `dnssec-validation auto;`
  * installer les outils de bind9 pour la sécurisation : 
     * `sudo apt install bind9-utils`
  * générer ensuite deux paires de clés, Key Signing Key (KSK) et Zone Signing Key (ZSK) : 
     * `dnssec-keygen -a RSASHA256 -b 1024 -f KSK l2-7.ephec-ti.be`
     * `dnssec-keygen -a RSASHA256 -b 1024 l2-7.ephec-ti.be`
  * ensuite référencez ces clés dans le fichier de zone du SOA externe : 
     * `$INCLUDE l2-7.ephec-ti.be.ksk.key`
     * `$INCLUDE l2-7.ephec-ti.be.zsk.key`
  * il nous reste plus qu'a signé notre zone dns avec la commande suivante : 
     * `dnssec-signzone -o l2-7.ephec-ti.be -N INCREMENT -t -k l2-7.ephec-ti.be.ksk.key db.l2-7.ephec-ti.be l2-7.ephec-ti.be.zsk.key`
  * et pour finir référencer ce fichier a la place de l ancien dans le fichier de zone : 
     * `file"/etc/bind/l2-7.ephec-ti.be.signed";`

##  Identification des risques résiduels (non-couverts par des contre-mesures)


#### NAMESHIELD, _3 attaques dns les plus connues_, [en ligne], https://blog.nameshield.com/fr/2017/09/06/3-attaques-dns-plus-communes-combattre/, (consulté le 29/04/2022)
#### AFNIC, _DNS types d'attaques et technique de sécurisation_, [en ligne] https://www.afnic.fr/wp-media/uploads/2021/01/DNS-types-dattaques-et-techniques-de-sécurisation.pdf, (consulté le 29/04/2022)
#### INFORMATIQUE MANIA, _les principaux type d'attaque dns et comment les empêché_, [en ligne], https://www.informatique-mania.com/securite/les-principaux-types-dattaques-dns-et-comment-les-empecherslug/, (consulté le 29/04/2022)
#### APNIC, _how to deploying dnssec wirh bind and ubuntu server_, [en ligne], https://blog.apnic.net/2019/05/23/how-to-deploying-dnssec-with-bind-and-ubuntu-server/, (consulté le 29/04/2022)