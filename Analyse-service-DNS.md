# Besoins techniques

Traduction du CdC en besoins techniques.  

Le client a besoin d'un server DNS , utilisé comme SOA Externe et Interne  
Le client a aussi besoin d'un résolveur, donc d'un DNS Externe qui se chargera de gérer les requêtes de l'extérieur  

# Identification et comparaison des solutions possibles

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
| D  	|   -SecureOS kernel<br>-Service DNS Guard	|   -Orienté sécurité	|   -Difficile d'implémenter	|


## Choix, descriptif précis et justification de la solution

Suite à notre analyse des différentes solutions envisagées, nous avons choisi de garder BIND9. Ce dernier nous permet toutes les utilisations dont nous avons besoin pour le DNS, c'est-à-dire un SOA interne et externe, mais aussi un résolveur. De plus, il offre une grande sécurité ce qui convient parfaitement pour la demande du client. 

## Eléments de configuration

Pour installer la solution, voici les étapes qu'il faudra suivre : 


- [X] Configurer les options dans `config/named.conf.options`  
- [X] Configurer les RR dans `config/db.l2-7.ephec-ti.be`  
- [X] Ajouter la zone `l2-7.ephec-ti.be` dans `config/named.conf.local`
- [X] Créer un container Docker pour le service DNS sur base du Dockerfile  
- [X] Lancer le Container Docker en spécifiant les ports tcp et udp  

## Source 

- https://en.wikipedia.org/wiki/Comparison_of_DNS_server_software 
- //BIND//
- https://en.wikipedia.org/wiki/BIND
- https://bind9.readthedocs.io/en/latest/security.html#dynamic-update-security
- //Dnsmasq//
- https://en.wikipedia.org/wiki/Dnsmasq
- https://unit42.paloaltonetworks.com/overview-of-dnsmasq-vulnerabilities-the-dangers-of-dns-cache-poisoning/
- //Secure64//
- https://en.wikipedia.org/wiki/Secure64_Software
- //Microsoft_DNS//
- https://en.wikipedia.org/wiki/Microsoft_DNS
