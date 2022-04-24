# Analyse du service Internes

Responsable : [Tommy Riquet](https://github.com/TommyRiquet)

Statut de l'étape : Pas commencée

## Besoins techniques 

- SOA Interne pour la zone woodytoys.be(l2-7.ephec-ti.be)
- Résolveur Interne pour effectuer des requêtes récursives, afin de ne pas dépendre de fournisseurs de services extérieurs pour la résolution de noms¹
- Serveur de fichiers pour permettre aux postes clients de se partager des fichiers
- [Schéma d'addressage des IPs](https://github.com/TommyRiquet/Projet-Admin-II/wiki/Sch%C3%A9ma-WoodyToys)
  
Afin de contrôler le traffic web généré par les employés, un proxy HTTP pourra être envisagé ([voir Sécurisation](https://github.com/TommyRiquet/Projet-Admin-II/wiki/S%C3%A9curisation-du-service-Internes))    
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
##### ¹Cahier de charge , [En ligne], https://github.com/TommyRiquet/Projet-Admin-II/blob/main/doc/Admin-II-Cdc-projet.pdf  , (Consulté le 24 avril 2022 ).  
  
##### ²Wikipedia, Serveur de fichiers, [En ligne], https://fr.wikipedia.org/wiki/Serveur_de_fichiers   , (Consulté le 24 avril 2022 ). 
##### ³Wikipedia,Serveur FTP, [En ligne],  https://fr.wikipedia.org/wiki/Serveur_FTP  , (Consulté le 24 avril 2022 ). 

#### Samba
##### ⁴Samba, [En ligne], https://www.samba.org/   , (Consulté le 24 avril 2022 ). 
##### ⁵Wikipedia, Samba(Informatique) ,[En ligne], https://fr.wikipedia.org/wiki/Samba_(informatique)    , (Consulté le 24 avril 2022 ). 
##### ⁶Wiki Samba, Documentation,[En ligne],  https://wiki.samba.org/index.php/User_Documentation    , (Consulté le 24 avril 2022 ). 

#### NFS
##### ⁷ubuntu-fr.org, Documentation [En ligne], https://doc.ubuntu-fr.org/nfs    , (Consulté le 24 avril 2022 ). 
##### ⁸Wikipedia, Network File System [En ligne],  https://fr.wikipedia.org/wiki/Network_File_System   , (Consulté le 24 avril 2022 ). 

#### ProFTPD
##### ⁹ProFTPD.org, [En ligne],  http://www.proftpd.org/   , (Consulté le 24 avril 2022 ). 
##### ¹⁰Github,ProFTPD Repo, [En ligne],  https://github.com/proftpd/proftpd   , (Consulté le 24 avril 2022 ). 
##### ¹¹Wikipedia, ProFTPD, [En ligne], https://fr.wikipedia.org/wiki/ProFTPd     , (Consulté le 24 avril 2022 ). 

#### FileZilla
##### ¹²wiki.filezilla-project.org, [En ligne], https://wiki.filezilla-project.org/Main_Page    , (Consulté le 24 avril 2022 ). 
##### ¹³wiki.filezilla-project.org, Documentation,[En ligne],  https://wiki.filezilla-project.org/Documentation  , (Consulté le 24 avril 2022 ). 

 
  
  
  
  
