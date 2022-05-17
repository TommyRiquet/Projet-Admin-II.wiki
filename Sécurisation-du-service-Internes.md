## SOA Interne 
### Identification des risques
  - DNS Cache poisonning : empoissonnement du cache DNS avec de fausses informations pour rediriger les utilisateurs vers de mauvais sites web  
  - DNS Spoofing : usurpation d'identité d'un serveur DNS afin de rediriger les utilisateurs
  - Attaque par déni de services  : DDOS ou DOS , saturer de requête le service pour rendre le service inaccessible. 

### Contre-mesures contrant les risques identifiés
  - Garder le logiciel mise à jour 
  - Utilisation de DNSSEC 
### Choix des contre-mesures et justification.
  - Mise en place de DNSSEC : Il s'agit de la méthode la plus commune et la plus simple de sécuriser un service DNS. DNSSEC permet l'authentification et l'encryptions par clé publique/privée des informations DNS, ce qui empêche les personnes malveillantes d'empoissonner le cache DNS. ([Voir Mise en place DNSSEC](https://github.com/TommyRiquet/Projet-Admin-II/wiki/S%C3%A9curisation-du-service-Internes#mise-en-place-de-dnssec))  
### Mise en place de DNSSEC  
- Générer la KSK :   
`dnssec-keygen -a RSAMD5 -f KSK -b 4096 -n ZONE l2-7.ephec-ti.be `
- Générer la ZSK :   
`dnssec-keygen -a RSAMD5 -f ZSK -b 4096 -n ZONE l2-7.ephec-ti.be `  
- Importer les clés dans le fichier de zone :  
```
$INCLUDE "/etc/bind/keys/l2-7.ephec-ti.be.zsk.key" ;
$INCLUDE "/etc/bind/keys/l2-7.ephec-ti.be.ksk.key" ;
```  
- Signer la zone :  
`dnssec-signzone -g -k ./l2-7.ephec-ti.be.ksk.key -o l2-7.ephec-ti.be ./db.l2-7.ephec-ti.be ./l2-7.ephec-ti.be.zsk.key`
  
- Redemarrer BIND :   
`service bind9 restart`  


## Résolveur 
### Identification des risques
  - DNS Cache poisonning : empoissonnement du cache DNS avec de fausses informations pour rediriger les utilisateurs vers de mauvais sites web  
  - DNS Spoofing : usurpation d'identité d'un serveur DNS afin de rediriger les utilisateurs
  - Attaque par déni de services  : DDOS ou DOS , saturer de requête le service pour rendre le service inaccessible. 

### Contre-mesures contrant les risques identifiés
  - Garder le logiciel mise à jour 
  - Limiter l'accès à la zone interne  

### Choix des contre-mesures et justification.

  - Limiter l'accès à la zone interne :  
    - Aller dans le fichier `named.conf.options`  
    - Ajouter les lignes suivantes :  
```
allow-query {
		192.168.1.0/24; //Direction
		192.168.2.0/24; //Commerciaux
		192.168.3.0/24; //Hangar
		192.168.4.0/24; //Atelier
		192.168.5.0/24; //Comptabilité
		192.168.6.0/24; //Secrétariats
};
```
- 
    - Sauvegarder le fichier 


## Serveur de fichiers  
### Identification des risques
- Accès aux fichiers libres par tous les utilisateurs.

### Contre-mesures contrant les risques identifiés

- Groupe avec des privilèges d'accès, de lecture et d'écrite de fichiers.
- Inaccessible de l'extérieur  

### Choix des contre-mesures et justification.
  
- L'utilisation de groupe pour définir un ensemble d'utilisateurs qui possèdent un niveau d'accès commun serait une bonne solution à notre problème. Chaque groupe possèderait un niveau de privilèges différents , permettant ainsi la lecture/écriture dans certains fichiers et des droits d'accès à certains répertoires. 
Par exemple : 
- Groupe Commerce : Lecture et écriture sur tous les répertoires concernant le marketing.  
- Groupe Comptabilité : Lecture et écriture sur tous les répertoires  concernant les salaires et la comptabilité 
- Groupe Direction : Lecture et écriture sur tous les fichiers  



#### Comment créer/gérer les groupes ?  
Samba se base sur les groupes systèmes définis dans `/etc/group`  
Voici quelques commandes utiles : 
- Créer un groupe :  `groupadd <arguments> <nom du groupe>`
- Ajouter un utilisateur dans un groupe : `usermod -a -G <nom du groupe> <nom de l'utilisateur>`
- Afficher les groupes disponibles : `groups`
- Supprimer un utilisateur d'un groupe : `deluser <nom de l'utilisateur> <nom du groupe>`

#### Comment ajouter des permissions de lecture/écriture pour un groupe ?  

- Aller vous dans le dossier `/etc/samba`  
- Editer le fichier `smb.conf`  
- Dans la section de votre répertoire : 
   - Permission de lecture : `read list = @<nom du groupe> / <nom de l'utilisateur>`
   - Permission d'écriture : `write list = @<nom du groupe> / <nom de l'utilisateur>`
   - Permission administratives : `admin users = @<nom du groupe> / <nom de l'utilisateur>`  
- Redémarrer ensuite le service avec la commande : `sudo systemctl restart smbd.service nmbd.service`

#### Sécurisation de l'Intranet  
Les services internes ne doivent pas être accessibles de l'extérieur.  
Pour vérifier cela, nous pouvons faire un Nmap pour récupérer les ports accessibles de l'extérieur .  

![image](https://user-images.githubusercontent.com/71312500/168874814-f5af54bb-14b2-42ce-ae76-f1a961d8edb0.png)
 

### Identification des risques résiduels (non-couverts par des contre-mesures)
  