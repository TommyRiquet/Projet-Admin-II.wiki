# Identification des risques  

- Le Spam est l'attaque mail la plus commune, elle consiste à inonder la boite mail de quelqu'un afin de camoufler d'éventuels e-mail important, ou de submergé le serveur mail. Cette attaque peut-être réaliser pour attaquer nos postes clients, mais les attaquants peuvent aussi décider d'utiliser notre serveur SMTP pour spammez d'autres adresses mail.

- Le DDOS, ou attaque par déni de service, consiste à bombarder un service de requête afin de le rendre indisponible pour les autres utilisateurs.

- Le Phishing, ou hameçonnage en français, consiste à envoyer un e-mail contenant un lien vers un site web frauduleux afin de récupérer des informations personnels ou des numéros de carte de crédit, ou encore un virus afin d'infecter l'ordinateur de la cible.

- L'attaque de l'homme du milieu, se passe lorsque la communication entre deux parties est corrompue et qu'un individu malveillant se glisse dans au milieu de celle-ci pour relayer, écouter et peut-être modifier les échanges.  


# Contre-mesures contrant les risques identifiés  

### Contre-mesure du SPAM : 
- L'utilisation d'un logiciel anti-spam : ce genre de logiciel se configure pour gérer le SPAM.
- Configurer le serveur SMTP afin de ne pas être en relai ouvert.

### Contre-mesure du DDOS : 
- Reverse Proxy : l'utilisation d'un proxy inverse empêche les attaquants de directement cibler le serveur Web. Ils attaqueront directement le proxy qui est configuré pour gérer les attaques DDOS

### Contre-mesure du PHISHING : 
- Logiciel contre le phishing : ce genre de logiciel se configure pour gérer le Phishing en utilisant des protocoles tel que SPF, DKIM ou encore DMARC.

### Contre-mesure de L'ATTAQUE DE L'HOMME DU MILIEU :
- Afin de sécuriser le service contre l'attaque de l'homme du milieu , il faudrait mettre en place le cryptage TLS(**T**ransport **L**ayer **S**ecurity) afin de rendre les communications impossible à écouter.


# Choix des contre-mesures et justification.  
### Utilisation de MailScanner 
Nous avons choisi d'utiliser MailScanner pour la sécurité car c'est un très bon logiciel anti-spam et il a tout récemment introduit un nouveau module anti-phishing, il est open-source et est disponible sur Linux sous license public générale.  
MailScanner utilise tout un tas de technologies, de l'anti-virus avec ClamAV jusqu'à l'anti-spam avec SpamAssassin, il est encore souvent mise à jour avec leur dernière version stable 5.3.4 datant du 4 Décembre 2020.  
  
  
###### Installation 
- L'installation sur Linux se fait assez facilement, il suffit de se rendre sur la page Github officiel de MailScanner ([Voir Github MailScanner](https://github.com/MailScanner)) afin de télécharger la dernière version.   

![image](https://user-images.githubusercontent.com/71312500/167918942-2e7f718d-5c53-4436-9886-1e1ec963c61c.png)  

- Une fois que c'est téléchargé, installer celle-ci avec votre utilitaire de gestion de paquets.  
- Ensuite, executez le script /usr/sbin/ms-configure pour commencer la phase de configuration.  
- Des interfaces utilisateurs sont disponibles pour MailScanner, tel que MailWatch ou MailBorder, mais il est déconseillé de les installer sur un serveur Mail car elles impactent les performances.

##### Comment ça fonctionne ?  
MailScanner utilise Spamassassin pour contrer le SPAM de boite mail. Celui-ci utilise deux protocoles très connu dans l'implémentation du service Mail, DKIM(DomainKeys Identified Mail) et SPF(Sender Policy Framework).    
![](https://media.emailonacid.com/wp-content/uploads/2012/12/SpamAssassin-result-example.jpg)  
  
Spamassassin utilise DKIM comme lien d'authentification entre le nom de domaine et le message en se basant sur la signature cryptographique du message et de l'entête. Cette signature permet donc de vérifier l'intégrité du message et d'authentifier le domaine de l'expéditeur.  
  

Spamassassin peut utilisé SPF comme moyen d'authentification, celui-ci empêche des personnes non-authentifié d'envoyer des mails à partir de n'importe quel domaines. Il utilise un Ressource Record SPF contenant la liste des IPs autorisés à utiliser le nom de domaine.  
Exemple : 
`v=spf1 ip4:1.2.3.4/24 ip4:5.6.7.8/24 -all`  
- v = Version du Ressource Record  
- ip4 = Adresse IPV4 autorisé
- ip6 = Adresse IPV6 autorisé
- -all = Indique que les autres adresses IP ne sont pas autorisés  



### Chiffrement des communications  
##### L'installation du protocole TLS 
Pour la configuration de TLS, nous aurons besoin de : 
1. Un certificat CA(certificate authority)
2. Une clé de certificat
3. Le certificat ROOT de notre CA

Ensuite, pour activer TLS, il faut : 
1. Créer un nouveau répertoire dans /opt/pmx6/posfix/etc/ nommé /certs  
2. Placez nos certificats dans ce répertoire 
3. Modifier le fichier main.cf de postfix en y ajoutant les lignes suivantes
```
# ------ Enable TLS -------
    smtpd_use_tls = yes
    smtpd_tls_key_file = /opt/pmx6/postfix/etc/certs/MyCertKey.pem
    smtpd_tls_cert_file = /opt/pmx6/postfix/etc/certs/MyCert.pem
    smtpd_tls_CAfile = /opt/pmx6/postfix/etc/certs/CaCert.pem
    smtpd_tls_loglevel =  3
    smtpd_tls_received_header = yes
    smtpd_tls_session_cache_timeout = 3600s
    tls_random_source = dev:/dev/urandom
# ------ END TLS ------- 
```
4. Sauvegarder le fichier main.cf  
5. Redémarrez Postfix avec `postfix restart`  

Et voila, votre communication est désormais chiffrer =)


### Relai Ouvert  
Un relai ouvert arrive lorsqu'un serveur SMTP autorise le relai d'emails à travers sa machine.  
Des personnes malveillantes peuvent donc se connecter au serveur afin de spammer d'autres adresses email.  
Nous devons donc désactiver cette fonctionnalité sur notre serveur SMTP.  
##### Configuration 
- Allez dans `/etc/postfix`
- Modifier le fichier `main.cf`
- Rechercher la ligne `smtpd_sender_restrictions = `
- Ajoutez y les options que vous voulez, Exemple :
   - reject_unknown_sender_domain : refuse les emails de domaines inconnus
   - permit_sasl_autheticated : authentification obligatoire pour envoyer des emails  

##### Vérification 
Afin de vérifier si le relai a bien été fermé , bous pouvons utiliser l'outil gratuit [MXTOOLbox](https://mxtoolbox.com/diagnostic.aspx).  
Dans notre cas, vu que le service Mail n'a pas été implémenté ,nous ne pouvons pas tester.









