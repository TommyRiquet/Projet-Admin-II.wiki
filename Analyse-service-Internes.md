# Analyse du service Internes

Responsable : [Tommy Riquet](https://github.com/TommyRiquet)

Statut de l'étape : Pas commencée

## Besoins techniques 

- SOA Interne
- Résolveur Interne
- [Schéma d'addressage des IPs](https://github.com/TommyRiquet/Projet-Admin-II/wiki/Sch%C3%A9ma-WoodyToys)

## Identification et comparaison des solutions possibles

### SOA Interne / Résolveur Interne
#### Comparatif des solutions possibles 

L'analyse du SOA Interne et du Résolveur sera la même que l'analyse du SOA Externe.  
[Voir Analyse DNS](https://github.com/TommyRiquet/Projet-Admin-II/wiki/Analyse-service-DNS)



### Gestionnaire de partage de fichiers
#### Comparatif des solutions possibles

-
-
-
-
-


## Schéma du réseau WoodyToys

![schema_archi_WoodyToys](https://user-images.githubusercontent.com/71312500/163816069-a1133922-cdda-4a0e-9867-a3978ef7ed5e.jpg)


Ce schéma est divisé en 3 zones ;  
-La DMZ (Demilitarized Zone) composé des services accessible de l'extérieur et l'intérieur du réseau  
-La Zone Interne composé des services internes du réseau  
-Le Lan composé des différents postes clients  

Le SOA Interne et le Résolveur se trouve tous les deux dans la zone Interne, car ils ne sont pas accessibles de l'extérieur.  

<br/>
Voici un tableau représentant l'adressage IP du réseau  

| DMZ |  192.168.0.0/24 |  
|---|---|
| SOA Externe | 192.168.0.1 |
| Serveur Web | 192.168.0.2 |
| Serveur Mail | 192.168.0.3 |
| Serveur VoiP | 192.168.0.4 |

| Zone Interne |  192.168.255.0/24 |  
|---|---|
| SOA Interne | 192.168.255.1 |
| Résolveur Interne | 192.168.255.2 |
| File Server | 192.168.255.3 |
| Database | 192.168.255.4 |

| LAN | |  
|---|---|
|  Direction | 192.168.1.0/24 |
|  Commerciaux | 192.168.2.0/24 |
|  Hangar | 192.168.3.0/24 |
|  Atelier | 192.168.4.0/24 |
|  Comptabilité | 192.168.5.0/24 |
|  Secrétariats | 192.168.6.0/24 |


## Liste des tâches

-  Installer le Résolveur 
-  Installer le SOA Interne 
-  Ecrire le fichier de zone correspondant au schéma d'adressage 
-  Installer le Serveur de fichier 
-  Configurer le Serveur de fichier
