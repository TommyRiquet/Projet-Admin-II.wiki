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



### Partage de fichiers
#### Comparatif des solutions possibles

| Solution | Protocole |  OS | Open source | Documentation |
|---|---|---|---|---|
| Samba | SMB (Server Message Block)/CIFS(Common Internet File System) | Windows, Unix et MacOS | Oui |Très Complète | 
| ProFTPd | FTP (File Transfer Protocol) | Unix | Oui | Insuffisante |  
| FileZilla Server | FTP (File Transfer Protocol) | Windows | Oui | Suffisante |  
| NFS Server | NFS (Network File System)   | Principalement Unix | Oui | Suffisante | 

## Choix, descriptif précis et justification de la solution
#### Samba
Suite à l'analyse faite précédemment, nous avons décidé d'utiliser Samba pour implémenter un serveur de fichiers dans le réseau.
Samba est compatible avec tous les Systèmes d'exploitation, et possède une hiérarchisation des fichiers qui est très utile dans l'utilisation d'un serveur de fichiers
Samba possède aussi une grande documentation, traduite en plusieurs langages, et de très nombreux tutoriels sur Internet pour résoudre les éventuels problèmes qu'on pourrait rencontrer lors de l'implémentation. 


## Liste des tâches

-  Installer le Résolveur 
-  Installer le SOA Interne 
-  Ecrire le fichier de zone correspondant au schéma d'adressage 
-  Installer le Serveur de fichier 
-  Configurer le Serveur de fichier


## Sources
https://fr.wikipedia.org/wiki/Serveur_de_fichiers  
https://fr.wikipedia.org/wiki/Serveur_FTP  
  
https://www.samba.org/ 
https://fr.wikipedia.org/wiki/Samba_(informatique)  
https://wiki.samba.org/index.php/User_Documentation   
  
https://doc.ubuntu-fr.org/nfs  
https://fr.wikipedia.org/wiki/Network_File_System  
  
http://www.proftpd.org/  
https://github.com/proftpd/proftpd  
https://fr.wikipedia.org/wiki/ProFTPd   
  
https://wiki.filezilla-project.org/Main_Page  
https://wiki.filezilla-project.org/Documentation  