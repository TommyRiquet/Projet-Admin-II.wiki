# Besoins techniques

Traduction du CdC en besoins techniques.  

Le client a besoin d'un server DNS , utilisé comme SOA Externe et Interne  
Le client a aussi besoin d'un résolveur, donc d'un DNS Externe qui se chargera de gérer les requêtes de l'extérieur  

# Identification et comparaison des solutions possibles

Par ex : 

## Descriptif des solutions possibles
- A. BIND9 : BIND est le plus utilisé , 79% des serveurs en 2008 d'après Wikipedia, BIND9 est la dernière version de celui-ci 
- B. Microsoft DNS : Service DNS de Microsoft 
- C. Dnsmasq : server léger sous Linux, utilisé pour un petit réseau ou un poste de travail
- D. Secure64 DNS : Crée par Secure64 Software Corporation , il est utilisé par quelques grosses boites tel que Verizon ou Movistar


## Comparatif (non finalisé)

| Solution |  Sécurité	|   Avantage 	|   Inconvénient |
|---   |---	|---	|---	|
| A     |   - ACL<br>-Chroot<br>-Setuid<br>-Dynamic Update Security|   -Le plus utilisé<br>-Facile d'utilisation	|   -Lourd	|
| B  	|  -Microsoft defender<br>	|  -mise a jours rapide<br>-grosse équipe	|   -sous Windows Server<br>	|
| C  	|   	|   -Hyper léger<br>-sous Linux	|   -très vulnérable<br>	|
| D  	|   -SecureOS kernel<br>-Service DNS Guard	|   -Orienté séciruté	|   -Difficile d'implémenter	|


## Choix, descriptif précis et justification de la solution

Suite à l'analyse, nous préconisons la solution du NAS parce que <argument 1> et <argument 2>.  Le modèle XX avec des disques durs YY paraît particulièrement adapté au client parce que <argument 3> et <argument 4>.  Le NAS possède en plus un serveur web permettant de consulter les photos depuis l'extérieur du réseau domestique du client.  (etc.) 


## Eléments de configuration

Pour installer la solution, voici les étapes qu'il faudra suivre : 


- [x] Sur le Server DNS, installer la configuration DNS 

