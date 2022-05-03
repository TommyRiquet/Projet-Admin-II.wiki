# Besoins techniques

Traduction du CdC en besoins techniques.  

Le client a besoin d'un server DNS , utilisé comme SOA Externe et Interne  
Le client a aussi besoin d'un résolveur, donc d'un DNS Externe qui se chargera de gérer les requêtes de l'extérieur  

le SOA externe sera placer en DMZ pour permettre de maximiser la sécurité du SOA interne qui n'accèdera pas directement à internet avec ce type d'architecture  

# Identification et comparaison des solutions possibles

## Descriptif des solutions possibles
- A. BIND9 : BIND est le plus utilisé , 79% des serveurs en 2008 d'après Wikipedia, BIND9 est la dernière version de celui-ci¹ ² 
- B. Microsoft DNS : Service DNS de Microsoft¹ ⁷
- C. Dnsmasq : server léger sous Linux, utilisé pour un petit réseau ou un poste de travail¹ ⁴
- D. Secure64 DNS : Crée par Secure64 Software Corporation , il est utilisé par quelques grosses boites tel que Verizon ou Movistar¹ ⁶


## Comparatif 

| Solution | open source | déploiement |  Sécurité | Fonction | Documentation | prix |
|---   |---	|---	|---	|---   |---   |---   |
| A     | oui | -Windows<br>-Unix<br>-le plus deploiyé |  - ACL<br>-Chroot<br>-Setuid<br>-Dynamic Update Security| -resoler<br>-SOA interne<br>-SOA externe | -Documentation riche et bien expliquée | gratuit | 
| B  	| non | -Windows | -Microsoft defender<br> | -SOA externe<br>-SOA interne | -documentation complète  |gratuit |
| C  	| oui | -Unix | -vulnérable | -resolveur uniquement | -documentation restreinte avec peu d'exemple | gratuit |
| D  	| non |  -Windows<br>-Unix | -SecureOS kernel<br>-Service DNS Guard | -SOA interne<br>-SOA externe | documentation très peu fournie | gratuit|


## Choix, descriptif précis et justification de la solution

Suite à notre analyse des différentes solutions envisagées, nous avons choisi de garder BIND9. Ce dernier nous permet toutes les utilisations dont nous avons besoin pour le DNS, c'est-à-dire un SOA interne et externe, mais aussi un résolveur. De plus, il offre une grande sécurité ce qui convient parfaitement pour la demande du client. Pour ce faire il possède différent niveau de sécurité :
* Des acces-liste qui permettent de limiter les postes pouvant accéder à certaine informations³
* Des chroot pour pouvoir modifier le répertoire racine³
* Le Setuid qui permet de changer les droit utilisateurs³
* La dynamic update security qui permet de chiffré l'authentification ce qui évite l'utilisation d'adresse ip ou de préfix réseaux³


## Eléments de configuration

Pour installer la solution, voici les étapes qu'il faudra suivre : 


- [X] Configurer les options dans `config/named.conf.options`  
- [X] Configurer les RR dans `config/db.l2-7.ephec-ti.be`  
- [X] Ajouter la zone `l2-7.ephec-ti.be` dans `config/named.conf.local`
- [X] Créer un container Docker pour le service DNS sur base du Dockerfile  
- [X] Lancer le Container Docker en spécifiant les ports tcp et udp  

## Source 

#### ¹Wikipédia, _Comparison of DNS server software_, [en ligne], https://en.wikipedia.org/wiki/Comparison_of_DNS_server_software  
#### ²Wikipédia, _BIND_, [en ligne], https://en.wikipedia.org/wiki/BIND  
#### ³Bind9, _dynamic update security_, [en ligne], https://bind9.readthedocs.io/en/latest/security.html#dynamic-update-security  
#### ⁴Wikipédia, _Dnsmasq_, [en ligne], https://en.wikipedia.org/wiki/Dnsmasq  
#### ⁵Unit42, _overview of dnsmasq vulnerabilities the dangers of dns cache poisoning_, [en ligne], https://unit42.paloaltonetworks.com/overview-of-dnsmasq-vulnerabilities-the-dangers-of-dns-cache-poisoning/  
#### ⁶Wikipédia, _Secure64 Software_, [en ligne], https://en.wikipedia.org/wiki/Secure64_Software  
#### ⁷Wikipédia, _Microsoft DNS_, [en ligne], https://en.wikipedia.org/wiki/Microsoft_DNS  


