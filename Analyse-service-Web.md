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

| Solution | Open Source |  Disponibilité | Configuration | Prix | Performance | Documentation |
|---|---|---|---|---|---|---|
| Apache| Oui | Unix et Windows	| Modulaire |   Gratuit	| Lourd | Très complète avec plein d'exemples |
| NGINX | Oui| Unix et Windows | Modulaire | Gratuit | Léger et très rapide | Complète |
| Microsoft IIS| Non | Windows | Limité	| Payant | Lourd | Insuffisante |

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
https://fr.wikipedia.org/wiki/Serveur_web  
https://fr.wikipedia.org/wiki/Apache_HTTP_Server  
https://httpd.apache.org/    
https://fr.wikipedia.org/wiki/NGINX  
https://www.nginx.com/  
https://fr.wikipedia.org/wiki/Internet_Information_Services  
https://www.iis.net/  
