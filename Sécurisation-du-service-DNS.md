## Identification des risques  
* DoS/DDoS ou "attaque par dénis de service" : c'est le fait de surcharger un serveur en envoyer une surcharge du nombre de requêtes.  
  * Le but : empêcher l'accès aux utilisateurs
* Spoofing et cache poisoning : l'objectif est de rediriger un utilisateur vers un site frauduleux et/ou malveillant. Ce sont les faiblesses du protocole DNS et son implémentation dans les serveurs de nom de domaine qui sont utilisé pour cette attaque.
  * Les buts : 
     * Rediriger les utilisateurs sur des pages frauduleuses 
     * La récupération des données personnelles de l'utilisateur 

##  Contre-mesures contrant les risques identifiés
* assurer la redondance en cas de serveur infecter
* utiliser une version mise à jour du logiciel DNS sur les différents serveur 
* surveiller régulièrement l'état des différents serveur ainsi que leurs configurations 
* mettre en place un DNSSEC
* configurer le DNS pour qu'il ne fasse pas confiance aux autres DNS 
* réduire la cache 
* limiter les requêtes récursives

##  Choix des contre-mesures et justification.
* mettre à jour Bind9 : 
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
  * et pour finir référencer ce fichier a la place de l'ancien dans le fichier de zone : 
     * `file"/etc/bind/l2-7.ephec-ti.be.signed";`

# MXTollBox : 
![Capture d’écran 2022-05-15 153611](https://user-images.githubusercontent.com/71373028/168475786-ac69955d-2504-4c0f-b251-3a97c8717ee8.jpg)



#### NAMESHIELD, _3 attaques dns les plus connues_, [en ligne], https://blog.nameshield.com/fr/2017/09/06/3-attaques-dns-plus-communes-combattre/, (consulté le 29/04/2022)
#### AFNIC, _DNS types d'attaques et technique de sécurisation_, [en ligne] https://www.afnic.fr/wp-media/uploads/2021/01/DNS-types-dattaques-et-techniques-de-sécurisation.pdf, (consulté le 29/04/2022)
#### INFORMATIQUE MANIA, _les principaux type d'attaque dns et comment les empêché_, [en ligne], https://www.informatique-mania.com/securite/les-principaux-types-dattaques-dns-et-comment-les-empecherslug/, (consulté le 29/04/2022)
#### APNIC, _how to deploying dnssec wirh bind and ubuntu server_, [en ligne], https://blog.apnic.net/2019/05/23/how-to-deploying-dnssec-with-bind-and-ubuntu-server/, (consulté le 29/04/2022)