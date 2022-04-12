# Analyse du service Internes

Responsable : [Tommy Riquet](https://github.com/TommyRiquet)

Statut de l'étape : Pas commencée

## Besoins techniques 

- SOA Interne
- Résolveur Interne
- [Schéma d'addressage](https://github.com/TommyRiquet/Projet-Admin-II/wiki/Sch%C3%A9ma-WoodyToys)

## Identification et comparaison des solutions possibles

### Résolveur Interne
#### Comparatif des solutions possibles 

| Solution |  Sécurité	|  Fonction(s)  |  Prix  | 
|---   |---	|---	|---	|
| BIND9     |   DNSSEC	|  SOA Externe et Interne, Résolveur |  Gratuit  | 
| Microsoft DNS  |   DNSSEC    |  SOA Externe et Interne, Résolveur |  Payant | 
| DnsMasq  	|    DNSSEC   |  Résolveur |  Gratuit  | 
| Secure64 DNS |   DNSSEC    |  SOA Externe et Interne |  Payant |


Lister les candidats répondant aux besoins techniques.  Décrire leurs spécificités, et les comparant sur base d'éléments étayés par des sources fiables (ex : si vous indiquez que tel logiciel est plus rapide que tel autre, fournissez une référence vers un benchmark comparatif). 

## Choix et justification d'une solution

Parmi les candidats identifiés plus haut, présenter celui qui a été choisi.  Indiquez quels éléments ont permis de sélectionner cette solution particulière, et mettez en avant en quoi elle convient spécifiquement au besoin client.  

## Schéma du réseau WoodyToys

![schéma architecture réseau WoodyToys](https://user-images.githubusercontent.com/71312500/162999577-53557f1c-b9e3-4766-8dcc-a8b976d2e311.png)

Ce schéma est divisé en 3 zones ;  
-La DMZ (Demilitarized Zone) composé des services accessible de l'extérieur et l'intérieur du réseau  
-La Zone Interne composé des services internes du réseau  
-Le Lan composé des différents postes clients  


## Liste des tâches

Présentation des tâches à effectuer pour configurer le service.  Le responsable de la configuration coche les cases réalisées au fur et à mesure de l'avancement.  

Ex : 

- [] Installer le serveur, 
- [] Limiter les requêtes aux clients internes
- [] Ecrire le fichier de zone
- [] Connecter la base de données au serveur web
- [] ... 
