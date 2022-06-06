# Conventions et bonnes pratiques pour le repository

- La langue utilisée dans la documentation ainsi que les commentaires est le français.
- Convention de nommage : 
  - camelCase : variable 
  - PascalCase : fonction de configuration 
  - kebab-case : fichier pouvant être utilisé dans des URL
  - Snake_Case : variable et fonction 
- Le wiki est divisé en quatre parties pour chaque service : 
  - Analyse : recherche et condenser les informations pour configurer le service. 
  - Configuration : résumer dans le wiki toutes les étapes faites durant la configuration.
  - Documentation : explication de l'organisation du service et de la maintenance.
  - Sécurisation : recherche et explication des différents risques encourus ainsi que leurs solutions.
- Les commits sont réaliser lors de modification du code sur les VPS.
- Les différentes bibliographies sont réalisées en respectant des conventions bien précises.
- Arborescence des fichiers de configuration : 
  ```
  WoodyToy
  ├─ README.md
  └─ SysAdmin
     ├─ DMZ
     │  ├─ DNS
     │  │  ├─ config
     │  │  │  ├─ db.l2-7.ephec-ti.be
     │  │  │  ├─ named.conf
     │  │  │  ├─ named.conf.default-zones
     │  │  │  ├─ named.conf.local
     │  │  │  └─ named.conf.options
     │  │  └─ Dockerfile
     │  ├─ VOIP
     │  │  ├─ config
     │  │  │  ├─ extention.conf
     │  │  │  ├─ sip.conf
     │  │  │  ├─ user.conf
     │  │  │  └─ voicemail.conf
     │  │  └─ Dockerfile   
     │  ├─ WEB
     │  │  ├─ DB
     │  │  │  ├─ db_woodytoys
     │  │  │  │  └─ db_data
     │  │  │  │     └─ woodytoys.sql
     │  │  │  └─ mysql
     │  │  │     └─ Dockerfile
     │  │  ├─ config
     │  │  │  ├─ sites-available
     │  │  │  │  ├─ WoodyToys-B2B.conf
     │  │  │  │  ├─ WoodyToys-vitrine.conf
     │  │  │  │  └─ WoodyToys.conf
     │  │  │  └─ apache2.conf
     │  │  └─ www
     │  ├─ .env
     │  └─ docker-compose.yml 
     ├─ doc
     │  ├─ Admin-II-Cdc-projet.pdf
     │  └─ Admin-II-enoncé-projet.pdf
     ├─ service interne 
     │  ├─ Resolver
     │  │  ├─ Dockerfile
     │  │  ├─ named.conf
     │  │  ├─ named.conf.default-zone
     │  │  ├─ named.conf.local
     │  │  └─ named.conf.options
     │  ├─ SOA interne
     │  │  ├─ db.internl2-7.ephec-ti.be
     │  │  ├─ Dockerfile
     │  │  ├─ named.conf
     │  │  ├─ named.conf.default-zone
     │  │  ├─ named.conf.local
     │  │  └─ named.conf.options
     │  └─ server file
     │     └─ Dockerfile
     └─ README.md


# Workflow de développement

Sur base de l'analyse du service réaliser au préalable, nous écrivons un Dockerfile qui servira de point de départ. Une fois le Dockerfile opérationnel, nous pouvons passer à la configuration du service en tenant compte de l'analyse faite sur base de recherche et du cahier des charges.
Quand les étapes de configuration évoquée dans l'analyse semblent implémentées totalement dans le service, nous pouvons passer à la documentation et à la sécurisation. Il est possible de commencer les recherches pour la sécurisation et les premières lignes de la documentation avant que la configuration ne soit terminée.
Lorsque chaque étape semble complètement terminée, elles sont soumises à une évaluation qui déterminera si oui ou non l'étape présentée doit être modifié.
Une fois que toutes les étapes sont validées, on peut considérer que le service est terminé et opérationnel.

![Untitled Diagram](https://user-images.githubusercontent.com/71373028/172175018-e612c4d2-80b6-4033-9785-13f7ec9f3d11.jpg)


# Etat d'avancement et de fonctionnement du prototype

## DMZ
### DNS : 

    Analyse validé : OK  
    Configuration validé : OK
    Documentation validé : en cours
    Sécurisation validé : OK  

### WEB : 

    Analyse validé : OK  
    Configuration validé : en cours 
    Documentation validé : OK  
    Sécurisation validé : en cours 

### MAIL : 

    Analyse validé : OK
    Configuration validé : en cours   
    Documentation validé : en cours   
    Sécurisation validé : en cours  

### VoIP : 

    Analyse validé : en cours  
    Configuration validé : en cours 
    Documentation validé : OK  
    Sécurisation validé : en cours

## Service interne : 

    Analyse validé : OK  
    Configuration validé : en cours 
    Documentation validé : en cours  
    Sécurisation validé : en cours 

# Organisation du travail

Nous avons décidé que lors de chaque cours en présentiel, nous ferions une mise à jour sur l'état d'avancement des réalisations des différents points du projet. En plus de ça, nous avons organisé certaines réunions en s'appelant sur discord, lors de chaque réunion que ce soit à l'école ou sur discord nous nous sommes mis d'accord sur ce qui devrait être réalisé pour la fois suivante.
Le projet se répartissait de base sur 3 VPS distincts, mais nous avons rencontré plusieurs problèmes avec deux d'entre eux qui n'ont pas su être réglés avant la fin du projet. A cause de ça, nous avons pris du retard sur les configurations qui devaient être déployés sur les VPS qui ont été inaccessibles pendant tout un temps jusqu'à ce qu'on choisisse de tout mettre dans le seul VPS fonctionnel. 

## Bilan 1 au 13/03

Nous avons réparti les différentes tâches du projet entre nous et avons mis en place le début du DNS en commençant par le ressource record.  

## Bilan 2 au 27/03 

La majeure partie du service DNS a été réalisée ainsi que le début des analyses pour d'autres services.
Nous avons également décidé de notre organisation et ou est-ce qu'on voulait arriver après le congé de Pâques.

## Bilan 3 au 18/04 

Bilan de notre avancement pendant le congé, mais aussi décision des technologies que nous utiliserons pour configurer les services. 

## Bilan 4 au 08/05 

Nous avons eu un problème avec deux des VPS ce qui nous a empêché d'avancer sur les configurations devant être déployé sur ces VPS, à la place nous avons avancé sur ce qui ne nécessitait pas les VPS. Nous avons décidé de tout mettre sur le VPS fonctionnel.  
Planification des configurations à faire pour finir le projet dans les temps.

