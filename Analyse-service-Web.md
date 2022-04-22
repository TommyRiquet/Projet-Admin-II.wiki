# Analyse du service Web

Responsable : [Tommy Riquet](https://github.com/TommyRiquet)

Statut de l'étape : en cours de réalisation  

# Besoins techniques

Le client présente quelques besoins techniques dans le cahier de charges:  
- 2 sites web hébergés sur un serveur web :  
1. Un portail Web public pour les visiteurs en HTML/CSS  
2. Un site de vente en ligne pour les revendeurs B2B en PHP/MySQL  
- Une DB pour contenir les données du site de vente ( clients, commandes, livraison, etc...)

# Identification et comparaison des solutions possibles

## Descriptif des solutions possibles  

- Apache : Le plus populaire, a été crée par la fondation Apache en 1995, il propose un serveur HTTP classique
- NGINX : Le plus performant, écrit par Igor Sysoev en 2004 , il propose un serveur Web en plus d'un reverse proxy
- IIS : Serveur Web proposé par Microsoft en 1995 sous Windows NT 3.51


## Comparatif

| Solution | Open Source |  Système(s) d'exploitation | Flexibilité | Prix | Performance | Documentation |
|---|---|---|---|---|---|---|
| Apache | Oui | Unix et Windows | Modulaire | Gratuit | ¹Contenu Statique : Lent<br>¹Contenu Dynamique : Rapide  | Très complète avec plein d'exemples |
| NGINX | Oui| Unix et Windows | Modulaire depuis NGINX version 1.11.5 | Gratuit | ²Léger et très rapide | Complète |
| Microsoft IIS | Non | Windows | Limité | Payant | ³Lourd | Insuffisante |

¹[Benchmark ( Apache - NGINX )](https://hackr.io/blog/nginx-vs-apache)  
²[Benchmark 2 ( Apache - NGINX )](https://www.rootusers.com/linux-web-server-performance-benchmark-2016-results/)  
³[Benchmark ( Microsoft IIS )](https://www.rootusers.com/windows-iis-speed-test-benchmark-2017-results/)  
  
## Choix, descriptif précis et justification de la solution

#### Serveur Apache HTTPS
Suite à l'analyse, nous avons décidé d'utiliser Apache, car même si NGINX est plus performant, Apache propose un module PHP très simple à implémenter, dont nous aurons besoin .  
Si l'utilisation d'un reverse proxy était demandé, nous aurions pu utiliser NGINX, mais ce n'est pas le cas.  
Étant le leader en terme de popularité, Apache est plus complète et il sera plus facile de trouver des réponses à nos éventuelles questions lors de  la configuration.  


## Eléments de configuration

Pour installer la solution, voici les étapes qu'il faudra suivre : 

- Vérifier la compatibilité du serveur avec les prérequis d'Apache  
- Installer Apache sur la machine
- Configurer les différents fichiers responsable du bon fonctionnement du serveur Web
- Mettre en place HTTPS
- Déployer la configuration dans un container Docker sur la machine 
- Configurer le backend en PHP pour la communication avec la DB


## Sources

##### Wikipedia, _Serveur Web_, [En ligne], https://fr.wikipedia.org/wiki/Serveur_web  , (Consulté le 15 avril 2022 ).  
##### Wikipedia, _APACHE HTTP Server_, [En ligne], https://fr.wikipedia.org/wiki/Apache_HTTP_Server , (Consulté le 15 avril 2022 ).  
##### Wikipedia, _NGINX_, [En ligne], https://fr.wikipedia.org/wiki/NGINX   , (Consulté le 15 avril 2022 ).  
##### Wikipedia, _Microsoft IIS_, [En ligne], https://fr.wikipedia.org/wiki/Internet_Information_Services  , (Consulté le 15 avril 2022 ).  
  
##### Apache, [En ligne], https://httpd.apache.org/ , (Consulté le 15 avril 2022 ).  
##### Nginx , [En ligne], https://www.nginx.com/, (Consulté le 15 avril 2022 ).  
##### Microsoft IIS , [En ligne], https://www.iis.net/  , (Consulté le 15 avril 2022 ).  

##### Benchmark, [En ligne], https://hackr.io/blog/nginx-vs-apache , (Consulté le 16 avril 2022 ).  

