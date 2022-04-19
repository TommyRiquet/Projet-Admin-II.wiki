# Analyse du service Internes

Responsable : [Tommy Riquet](https://github.com/TommyRiquet)

Statut de l'étape : Pas commencée

## Besoins techniques 

- SOA Interne
- Résolveur Interne
- Serveur de fichiers
- [Schéma d'addressage des IPs](https://github.com/TommyRiquet/Projet-Admin-II/wiki/Sch%C3%A9ma-WoodyToys)

## Identification et comparaison des solutions possibles

### SOA Interne / Résolveur Interne
#### Comparatif des solutions possibles 

L'analyse du SOA Interne et du Résolveur sera la même que l'analyse du SOA Externe.  
[Voir Analyse DNS](https://github.com/TommyRiquet/Projet-Admin-II/wiki/Analyse-service-DNS)



### Gestionnaire de partage de fichiers
#### Comparatif des solutions possibles

FTP (File Transfer Protocol) 
SMB (Server Message Block) sur un réseau local 
CIFS (Common Internet File System) 
NFS (Network File System) 
NCP (Netware Core Protocol)

## Choix, descriptif précis et justification de la solution
#### Samba qui utilise SMB
Compatibilité avec tous les systèmes d'exploitation
Hiérarchisation des fichiers


## Liste des tâches

-  Installer le Résolveur 
-  Installer le SOA Interne 
-  Ecrire le fichier de zone correspondant au schéma d'adressage 
-  Installer le Serveur de fichier 
-  Configurer le Serveur de fichier


## Sources
https://fr.wikipedia.org/wiki/Serveur_de_fichiers
https://fr.wikipedia.org/wiki/Samba_(informatique)
