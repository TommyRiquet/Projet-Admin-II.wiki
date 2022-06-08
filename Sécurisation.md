# Analyse de sécurité

## Identification des risques
### Attaque brute force pour ce connecter au VPS
C'est une opération malveillante ayant pour but de rentrer de force dans un endroit bloqué par un mot de passe automatiquement. Dans notre cas, le but est d'accéder aux VPS en ssh grâce au utilisateur présent sur les VPS. Cette attaque consiste à tester automatiquement les codes possibles grâce à une liste de mots ou mots de passe les plus utilisé. 

### Attaque par déni de service (Dos)
C'est le principe de surcharger le système afin qu'il ne réponde plus correctement aux requêtes du système ou de facilité la mise en place d'une autre attaque. Dans la même catégorie, les attaques par déni de service distribué (DDos) visent également les ressources du système, mais sont lancées par une multitude de machines différentes contrôlées par l'attaquant.

### Attaque de l'homme du milieu (MitM) 
Le but étant de s'insérer dans la communication entre un client et un serveur. Il existe différents types de MitM :
- Le détournement de session :  
Le principe est de substituer l'adresse IP du client afin que le serveur pence communiqués avec son client de confiance, mais en réalité, il communique avec un ordinateur malveillant.
- l'usurpation d'IP :  
L'attaquant envoie au système des communication afin de convaincre celui-ci qu'il est un utilisateur fiable pour accéder aux données. L'usurpateur envoie un paquet avec l'IP d'un utilisateur connu et fiable à la place de la sienne.
- Relecture :
L'attaquant ayant intercepté et enregistré une ancienne conversation qu'il a intercepté au préalable peut essayer de les réutiliser plus tard afin de se faire passer pour quelqu'un.

### Drive-by download
Le drive-by download est une attaque qui survient dans plusieurs cas différents tels que l'ouverture d'une pièce jointe malveillante dans un mail, l'installation d'un logiciel sur le web ou bien par clé USB. Le but de cette attaque étant d'installer un logiciel malveillant sur l'ordinateur le but étant de pouvoir agir directement sur l'ordinateur ciblé.

## Contre-mesures contrant les risques identifiés et justificatif 
- contre-mesure face aux brutes forces et DoS :
  - changer le port ssh par défaut ce qui permet d'éviter les bots qui attaquent automatiquement les ports par défaut
  - configurer Fail2ban qui permet de blacklister les IP qui voudraient forcer l'entrée dans les VPS 
  - installer un pare-feu afin de filtrer les utilisateurs qui veulent interagir avec le réseau
  - utiliser des mots de passe compliqué pour cela, il est conseillé d'utiliser des majuscules, des caractères spéciaux et des mots/phrase de passe le plus long possible. Éviter aussi d'utiliser plusieurs fois le même mot de passe pour plusieurs services

- contre-mesure face au Drive by Download :
Afin d'éviter ce genre d'attaque, il faut éviter l'installation abusive de différent plug-in qui augmenterais les failles du système. Il est également conseillé de maintenir tous les systèmes d'exploitation à jour sur chaque serveur.

- contre-mesure face à l'attaque de l'homme du milieu :   
Étant donné que le chiffrement et les certificats numériques offrent une sécurisation suffisante contre ce genre d'attaque nous permettant de garder l'intégrité des communications ainsi que leurs confidentialités, il n'est pas nécessaire d'installer des contre-mesures supplémentaire. Il est malgré tout possible de se faire attaquer si l'attaquant injecte directement l'attaque au cœur du système rendant vain le chiffrement de la communication.

## Contre-mesures mises en place
### SSH
Nous avons mis en place une connexion via ssh sur nos VPS avec l'impossibilité de se connecter par mot de passe par la suite. 
- générer les clés    
`ssh-keygen`
- copier votre clé   
`ssh-copy-id -i ~/.ssh/id_rsa.pub <user>@<ip user>`
- désactiver l'authentification par mots de passe en modifiant la ligne suivante dans /etc/ssh/sshd_config   
`PasswordAuthentication no`
- redémarrer enfin le service ssh   
`sudo service sshd restart`
### SSH root 
Dans le fichier de configuration /etc/ssh/sshd_config nous avons désactivé les permissions root    
- `PermitRootLogin no` uniquement quand toute les configuration fonctionne.

Relancer ensuite le service ssh grâce à : 
- `systemctl restart sshd`
### Fail2Ban
Pour contrer et bloquer des personnes ayant effectué un trop grand nombre de tentatives de mot de passe, nous utilisons Fail2ban qui permet de black-lister les IP ayant échoué trop de fois à la connexion. 
- le service s'instale et s'active comme ça :  
  
   ```
   sudo apt install fail2ban
   service start fail2ban
- configuration sshd du fichier /etc/fail2ban/jail.conf 

   ```
   [sshd]

   # To use more aggressive sshd modes set filter parameter "mode" in jail.local:
   # normal (default), ddos, extra or aggressive (combines all).
   # See "tests/files/logs/sshd" or "filter.d/sshd.conf" for usage example and details.
   #mode   = normal
   enabled = true
   port    = ssh
   logpath = %(sshd_log)s
   backend = %(sshd_backend)s
![Capture d’écran 2022-06-06 215124](https://user-images.githubusercontent.com/71373028/172237268-2e0dd042-efa9-4096-a6da-349027d7e195.jpg)
### Parfeu 
Pour filtrer l'accès on a installé un Parfeu grâce à ufw
- le service s'active dès son installation avec :  
   
    ```
    sudo apt install ufw
    service ufw start
- Nous utilisons dans le cadre de notre projet les configurations de base du service ufw. Normalement, toutes les configurations de base sont correctes, mais il faut tout de même vérifier le fichier /etc/default/ufw au cas où il y aurait eu un problème. Dans ce fichier vérifier l'IPv6 ainsi que les paramètres DEFAULT.
    ```
     IPV6=yes
     DEFAULT_INPUT_POLICY="DROP"
     DEFAULT_OUTPUT_POLICY="ACCEPT"
     DEFAULT_FORWARD_POLICY="DROP"
     DEFAULT_APPLICATION_POLICY="SKIP" 
![Capture d’écran 2022-06-06 215148](https://user-images.githubusercontent.com/71373028/172237319-f44f1b0b-34c2-44f4-9275-23b30abb10ee.jpg)
