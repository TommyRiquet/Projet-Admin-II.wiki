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
*

##  Identification des risques résiduels (non-couverts par des contre-mesures)


#### NAMESHIELD, _3 attaques dns les plus connues_, [en ligne], https://blog.nameshield.com/fr/2017/09/06/3-attaques-dns-plus-communes-combattre/, (consulté le 29/04/2022)
https://www.afnic.fr/wp-media/uploads/2021/01/DNS-types-dattaques-et-techniques-de-sécurisation.pdf
https://www.informatique-mania.com/securite/les-principaux-types-dattaques-dns-et-comment-les-empecherslug/