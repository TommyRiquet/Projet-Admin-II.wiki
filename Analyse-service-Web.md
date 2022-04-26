# Analyse du service Web

Responsable : [Tommy Riquet](https://github.com/TommyRiquet)

Statut de l'étape : en cours de réalisation  

# Besoins techniques

Le client présente quelques besoins techniques dans le cahier de charges:  
- 2 sites web hébergés sur un [serveur web](https://github.com/TommyRiquet/Projet-Admin-II/wiki/Sch%C3%A9ma-WoodyToys) :  
1. Un portail Web public pour les visiteurs en HTML/CSS  
2. Un site de vente en ligne pour les revendeurs B2B en PHP/MySQL  
- Une DB pour contenir les données du site de vente ( clients, commandes, livraison, etc...)
- [Schéma d'addressage](https://github.com/TommyRiquet/Projet-Admin-II/wiki/Sch%C3%A9ma-WoodyToys) : 
Le serveur Web se trouve dans la DMZ car il doit être accessible par les visiteurs de l'extérieur  

# Identification et comparaison des solutions possibles

## Descriptif des solutions possibles  

- Apache : Le plus populaire, a été crée par la fondation Apache en 1995², il propose un serveur HTTP classique⁵
- NGINX : Le plus performant, écrit par Igor Sysoev en 2004³ , il propose un serveur Web en plus d'un reverse proxy⁷
- IIS : Serveur Web proposé par Microsoft en 1995 sous Windows NT 3.51⁴


## Comparatif

| Solution | Open Source |  Système(s) d'exploitation | Flexibilité | Prix | Performance | Documentation |
|---|---|---|---|---|---|---|
| Apache | Oui | Unix et Windows | ****Modulaire | Gratuit | *Statique : Lent<br>*Dynamique : Rapide  | Très complète avec plein d'exemples |
| NGINX | Oui| Unix et Windows | ****Modulaire depuis NGINX version 1.11.5 | Gratuit | **Léger et très rapide | Complète |
| Microsoft IIS | Non | Windows | ****Modulaire depuis IIS 8 | Payant(License Windows)⁸ | ***Lent et pas optimisé | Insuffisante |

*[Benchmark ( Apache - NGINX )](https://hackr.io/blog/nginx-vs-apache)  
**[Benchmark 2 ( Apache - NGINX )](https://www.rootusers.com/linux-web-server-performance-benchmark-2016-results/)  
***[Benchmark ( Microsoft IIS )](https://www.rootusers.com/windows-iis-speed-test-benchmark-2017-results/)    
****Modulaire : Qui est fondé sur l'emploi du module. (Exemple : Architecture modulaire)  
  
## Choix, descriptif précis et justification de la solution

#### Serveur Apache HTTPS
Suite à l'analyse, nous avons décidé d'utiliser Apache, car même si NGINX est plus performant**, Apache propose un module PHP très simple à implémenter, dont nous aurons besoin .  
Apache est aussi favoris de part sa simplicité de configuration, par rapport à NGINX. Il est beaucoup plus facile à installer et à configurer que ce dernier.  
NGINX propose par contre un reverse proxy intégré⁷, mais après discussion, des solutions existent aussi du coté de chez Apache⁶.   

## Eléments de configuration

Pour installer la solution, voici les étapes qu'il faudra suivre : 

- Vérifier la compatibilité du serveur avec les prérequis d'Apache  
- Installer Apache sur la machine
- Configurer les différents fichiers responsable du bon fonctionnement du serveur Web
- Mettre en place HTTPS
- Déployer la configuration dans un container Docker sur la machine 
- Configurer le backend en PHP pour la communication avec la DB


## Sources

##### ¹Wikipedia, _Serveur Web_, [En ligne], https://fr.wikipedia.org/wiki/Serveur_web  , (Consulté le 15 avril 2022 ).  
##### ²Wikipedia, _APACHE HTTP Server_, [En ligne], https://fr.wikipedia.org/wiki/Apache_HTTP_Server , (Consulté le 15 avril 2022 ).  
##### ³Wikipedia, _NGINX_, [En ligne], https://fr.wikipedia.org/wiki/NGINX   , (Consulté le 15 avril 2022 ).  
##### ⁴Wikipedia, _Microsoft IIS_, [En ligne], https://fr.wikipedia.org/wiki/Internet_Information_Services  , (Consulté le 15 avril 2022 ).  
  
##### ⁵Apache, [En ligne], https://httpd.apache.org/ , (Consulté le 15 avril 2022 ).  
##### ⁶Apache, Security Tips, [En ligne], https://httpd.apache.org/docs/2.4/fr/misc/security_tips.html , (Consulté le 15 avril 2022 ).  
##### ⁷Nginx , [En ligne], https://www.nginx.com/, (Consulté le 15 avril 2022 ).  
##### ⁸Microsoft IIS , [En ligne], https://www.iis.net/  , (Consulté le 15 avril 2022 ).  
  
  
#### Benchmarks
##### Hackr.io, Benchmark ( Apache - NGINX ), [En ligne], https://hackr.io/blog/nginx-vs-apache , (Consulté le 22 avril 2022 ).  
##### Rootusers.com, Benchmark 2 ( Apache - NGINX ), [En ligne], https://www.rootusers.com/linux-web-server-performance-benchmark-2016-results/, (Consulté le 22 avril 2022 ).  
##### Rootusers, Benchmark ( Microsoft IIS ), [En ligne], https://www.rootusers.com/windows-iis-speed-test-benchmark-2017-results/ , (Consulté le 22 avril 2022 ).  

