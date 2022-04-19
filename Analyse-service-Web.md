# Analyse du service Web

Responsable : [Tommy Riquet](https://github.com/TommyRiquet)

Statut de l'étape : en cours de réalisation  

# Besoins techniques

Le client présente quelques besoins techniques dans le cahier de charges:  
- 2 sites web :  
1.Un portail Web public pour les visiteurs  
2.Un site de vente en ligne pour les revendeurs B2B  
- Site statique en HTML/CSS et dynamique en PHP/MySQL  
- Une DB pour contenir les données du site de vente ( clients, commandes, livraison, etc...)
- Un protocole qui permet aux différents sites web d'être sécurisés

# Identification et comparaison des solutions possibles

## Descriptif des solutions possibles
## Comparatif

| Solution | Open Source |  Disponibilité | Configuration | Prix | Performance | Documentation |
|---|---|---|---|---|---|---|
| Apache| Oui | Unix et Windows	| Modulaire |   Gratuit	| Lourd | Très complète avec plein d'exemples |
| NGINX | Oui| Unix et Windows | Facile mais moins modulaire | Gratuit | Léger et très rapide | Assez complète |
| Microsoft IIS| Non | Windows | Limité	| Payant | Modéré | Insuffisante |

## Choix, descriptif précis et justification de la solution

#### Serveur Apache HTTPS
Suite à l'analyse, nous avons décidé d'utiliser Apache, car même si NGINX est plus performant, Apache propose une documentation plus complète et plus d'exemples que ce dernier.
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
