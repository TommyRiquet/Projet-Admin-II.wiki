# Identification des risques  

- Le Spam est l'attaque mail la plus commune, elle consiste à inonder la boite mail de quelqu'un afin de camoufler d'éventuels e-mail important, ou de submergé le serveur mail.

- Le DDOS, ou attaque par déni de service, consiste à bombarder un service de requête afin de le rendre indisponible pour les autres utilisateurs.

- Le Phishing, ou hameçonnage en français, consiste à envoyer un e-mail contenant un lien vers un site web frauduleux afin de récupérer des informations personnels ou des numéros de carte de crédit, ou encore un virus afin d'infecter l'ordinateur de la cible.


# Contre-mesures contrant les risques identifiés  

### Contre-mesure du SPAM : 
- L'utilisation d'un logiciel anti-spam
- Procédure d'authentification des emails (SPF)

### Contre-mesure du DDOS : 
- Reverse Proxy

### Contre-mesure du PHISHING : 
- Logiciel contre le phishing 
- SPF
- DKIM
- DMARC

# Choix des contre-mesures et justification.  
### Utilisation de MailScanner 
Nous avons choisi d'utiliser MailScanner pour la sécurité car il agit en même temps contre le spam et contre le phishing. Il est open-source et est disponible sur Linux sous license public générale.
###### Installation 
L'installation sur Linux se fait assez facilement, il suffit de se rendre sur la page Github officiel de MailScanner ([Voir Github MailScanner](https://github.com/MailScanner)) afin de télécharger la dernière version.  
![image](https://user-images.githubusercontent.com/71312500/167918942-2e7f718d-5c53-4436-9886-1e1ec963c61c.png)
Une fois que c'est téléchargé, installer celle-ci avec votre utilitaire de gestion de paquets.  
Ensuite, executez le script /usr/sbin/ms-configure pour commencer la phase de configuration.  
Des interfaces utilisateurs sont disponibles pour MailScanner, tel que MailWatch ou MailBorder, mais il est déconseillé de les installer sur un serveur Mail car elles impactent les performances.


# Identification des risques résiduels (non-couverts par des contre-mesures)
