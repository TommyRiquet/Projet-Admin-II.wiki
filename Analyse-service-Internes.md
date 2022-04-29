# Analyse du service Internes

Responsable : [Tommy Riquet](https://github.com/TommyRiquet)

Statut de l'étape : Pas commencée

## Besoins techniques 

- SOA Interne pour la zone local.woodytoys.be(local.l2-7.ephec-ti.be)
- Résolveur Interne pour effectuer des requêtes récursives, afin de ne pas dépendre de fournisseurs de services extérieurs pour la résolution de noms¹
- Serveur de fichiers pour permettre aux postes clients de se partager des fichiers à travers le réseau
- [Schéma d'addressage des IPs](https://github.com/TommyRiquet/Projet-Admin-II/wiki/Sch%C3%A9ma-WoodyToys) : Les Services Internes se trouvent à l'intérieur de la zone interne car il ne doivent pas être accessibles de l'extérieur.
  
Afin de contrôler le traffic web généré par les employés, un proxy HTTP pourra être envisagé ([voir Sécurisation](https://github.com/TommyRiquet/Projet-Admin-II/wiki/S%C3%A9curisation-du-service-Internes))    
## Identification et comparaison des solutions possibles

### SOA Interne / Résolveur Interne
#### Comparatif des solutions possibles 

Lors de l'analyse DNS , nous avons déjà parcouru les différentes solutions possible pour le DNS.    
La solution choisi , BIND, pour le SOA Externe propose aussi un service de résolution de nom et un SOA Interne.  
Nous utiliserons donc BIND pour notre Résolveur et notre SOA Interne.   
[Lien vers l'Analyse DNS](https://github.com/TommyRiquet/Projet-Admin-II/wiki/Analyse-service-DNS)  
  
### Partage de fichiers  
  
#### Cloud VS Serveur dédié  
L'utilisation du cloud dans le cadre d'un partage de fichiers est une solution intéressante par rapport aux besoins de notre client.  
Avantages du cloud :  
- Pas de Serveur  
- Pas de maintenance  
- Pas de configuration  
  
Avantages d'un serveur dédié :  
- Plus de contrôle sur le stockage et les fichiers  
- Plus de sécurité  
- Peu d'utilisation de la bande passante 

Après cette comparaison, nous avons décidé de nous pencher vers l'utilisation d'un serveur dédié, au détriment de la facilité de mise en place d'un cloud .  

#### Comparaison des différents services de partage de fichiers 
Samba : logiciel développé par "The Samba Team" en 1992, qui permet l'implémentation des protocoles SMB/CIFS de Windows sur des machines Linux⁵  
ProFTPD : Serveur FTP libre sous Unix développé en 2000¹⁰  
Filezilla Server : Serveur FTP sous Windows développé par Tim Kosse¹⁵ en 2001  
NFS server : Serveur NFS sous Linux   
  
#### Comparatif des solutions possibles  

| Solution | Protocole |  OS | Open source |  Client-Serveur | IPV6 |Documentation | Shared Folder| User Interface |
|---|---|---|---|---|---|---|---|---|
| Samba | SMB (Server Message Block)<br>CIFS(Common Internet File System)⁴ | Windows, Unix⁴ et MacOS⁵ | Oui | Oui | Oui | Très Complète⁶ | Oui | - Explorateur de fichier avec l'adresse IP/nom de la machine <br> - Utilisation d'une interface Web tel que Smb4K ou Webmin¹⁶|
| ProFTPd | FTP (File Transfer Protocol)⁹ | Unix⁹ | Oui¹⁰ |   Oui |Oui| Suffisante¹¹ | Oui | - Client FTP (FileZilla Client) <br>|
| FileZilla Server | FTP (File Transfer Protocol)¹⁵ | Windows¹⁵ | Non¹³ |  Oui | Oui | Suffisante¹⁴ | Oui | - Client FTP (FileZilla Client,CyberDuck...)|
| NFS Server | NFS (Network File System)⁸   | Principalement Unix⁸ | Oui |  Oui | Oui | Suffisante⁷ | Oui | - Linux : Explorateur de fichier  <br> - Windows : NFS client (possibilité d'utiliser l'explorateur de fichier mais très complexe)  |


## Choix, descriptif précis et justification de la solution
#### Samba
Suite à l'analyse faite précédemment, nous avons décidé d'utiliser Samba pour implémenter un serveur de fichiers dans le réseau.  
Samba est compatible avec tous les Systèmes d'exploitation, et peut s'intégrer à un domaine Active Directory, pour gérer les identifications et les authentifications au réseau , peu importe l'OS de la machine client.  
Samba possède aussi une grande documentation, traduite en plusieurs langages, et de très nombreux tutoriels sur Internet pour résoudre les éventuels problèmes qu'on pourrait rencontrer lors de l'implémentation. 


## Liste des tâches

-  Installer le Résolveur  
-  Configurer les fichiers du Résolveur
-  Installer le SOA Interne 
-  Configurer les fichiers du SOA Interne   
-  Ecrire le fichier de zone correspondant au schéma d'adressage de la zone 
-  Installer Samba sur le Serveur de fichier 
-  Configurer Samba sur le Serveur de fichier
-  Créer des fichiers à partager sur le serveur de fichier



## Sources  
##### ¹Cahier de charge , [En ligne], https://github.com/TommyRiquet/Projet-Admin-II/blob/main/doc/Admin-II-Cdc-projet.pdf  , Virginie Van den Schrieck ,(Consulté le 24 avril 2022 ).  
  
##### ²Wikipedia, Serveur de fichiers, [En ligne], https://fr.wikipedia.org/wiki/Serveur_de_fichiers   , (Consulté le 24 avril 2022 ). 
##### ³Wikipedia,Serveur FTP, [En ligne],  https://fr.wikipedia.org/wiki/Serveur_FTP  , (Consulté le 24 avril 2022 ). 

#### Samba
##### ⁴Samba, [En ligne], https://www.samba.org/   , The Samba Team,(Consulté le 24 avril 2022 ). 
##### ⁵Wikipedia, Samba(Informatique) ,[En ligne], https://fr.wikipedia.org/wiki/Samba_(informatique)    , (Consulté le 24 avril 2022 ). 
##### ⁶Wiki Samba, Documentation,[En ligne],  https://wiki.samba.org/index.php/User_Documentation  , The Samba Team , (Consulté le 24 avril 2022 ).  
##### ¹⁶Samba, GUI Information,[En ligne],  https://www.samba.org/samba/GUI/  , The Samba Team , (Consulté le 27 avril 2022 ). 

#### NFS
##### ⁷ubuntu-fr.org, Documentation [En ligne], https://doc.ubuntu-fr.org/nfs    ,wiki-corrector-bot , (Consulté le 24 avril 2022 ). 
##### ⁸Wikipedia, Network File System [En ligne],  https://fr.wikipedia.org/wiki/Network_File_System   , (Consulté le 24 avril 2022 ). 
##### ¹⁸Github, Simple NFS GUI[En ligne], https://github.com/Philippe734/Simple.NFS.GUI  , Philippe734 ,(Consulté le 24 avril 2022 ). 


#### ProFTPD
##### ⁹ProFTPD.org, [En ligne],  http://www.proftpd.org/   , The ProFTPD Project,  (Consulté le 24 avril 2022 ). 
##### ¹⁰Github,ProFTPD Repo, [En ligne],  https://github.com/proftpd/proftpd   , The ProFTPD Project,  (Consulté le 24 avril 2022 ).  
##### ¹¹ProFTPD.org,Documentation, [En ligne],  http://www.proftpd.org/docs/   ,  The ProFTPD Project, (Consulté le 24 avril 2022 ).  
##### ¹²Wikipedia, ProFTPD, [En ligne], https://fr.wikipedia.org/wiki/ProFTPd     , (Consulté le 24 avril 2022 ). 
##### ¹⁷Howtoforge, ProFTPD Web Interface and Gui Tools, [En ligne], https://www.howtoforge.com/proftpd_web_interface_gui_tools     , Debian Help,(Consulté le 27 avril 2022 ). 


#### FileZilla
##### ¹³wiki.filezilla-project.org, [En ligne], https://wiki.filezilla-project.org/Main_Page    , (Consulté le 24 avril 2022 ). 
##### ¹⁴wiki.filezilla-project.org, Documentation,[En ligne],  https://wiki.filezilla-project.org/Documentation  , (Consulté le 24 avril 2022 ). 
##### ¹⁵Wikipedia, FileZilla Server,[En ligne],   https://fr.wikipedia.org/wiki/FileZilla_Server  , (Consulté le 24 avril 2022 ). 

  
  
  
  
