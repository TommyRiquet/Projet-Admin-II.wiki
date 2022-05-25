# Analyse de sécurité

## Identification des risques
### Attaque brute force pour ce connecter au VPS 
C'est une opération malveillante ayant pour but de rentrer de force dans un endroit bloqué par un mot de passe automatiquement. Dans notre cas, le but est d'accéder au VPS en ssh grâce au utilisateur présent sur le VPS. Cette attaque consiste à tester automatiquement les codes possibles grâce à une liste de mots ou mots de passe les plus utilisé. 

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

## Contre-mesures contrant les risques identifiés et justificatif 
- contre mesure face au brute force et DoS : 
  - changer le port ssh par default ce qui permet d'éviter les bots qui attaque automatiquement les ports par default 
  - configurer Fail2ban qui permet de blacklister les IP qui voudraient forcer l'entrée dans le VPS 
  - installer un pare-feu affin de filtrer les utilisateurs qui veulent interagir avec le réseau
  - utiliser des mot de passe compliquer pour cela il est conseillé d'utiliser des majuscules, des caractères spéciaux et des mots/phrase de passe le plus long possible. Eviter aussi d'utiliser plusieurs fois le même mot de passe pour plusieurs services

- contre mesure face au Drive by Download :   
Afin d'éviter ce genre d'attaque il faut éviter l'installation abusive de différent plug-in qui augmenterais les failles du système. Il est également conseillé de maintenir tous les systèmes d'exploitation à jour sur chaque serveur.

- contre-mesure face à l'attaque de l'homme du milieu :   
Étant donné que le chiffrement et les certificats numériques offrent une sécurisation suffisante contre ce genre d'attaque, permettant de garder l'intégrité des communications ainsi que leurs confidentialités. Il est malgré tout possible de se faire attaquer si l'attaquant injecte directement l'attaque au cœur du système rendant vain le chiffrement de la communication.

## Contre-mesures mises en place
### SSH
nous avons mis en place une connexion via ssh sur nos VPS avec l'impossibilité de se connecté par mot de passe par la suite 
- générer les clés    
`ssh-keygen`
- copier votre clé   
`ssh-copy-id -i ~/.ssh/id_rsa.pub <user>@<ip user>`
- désactiver l'authentification par mots de passe en modifiant la ligne suivante dans /etc/ssh/sshd_config   
`PasswordAuthentication no`
- redémarrer enfin le service ssh   
`sudo service sshd restart`
### Fail2Ban
Pour contrer et bloquer des personnes ayant effectuer un trop grand nombre de tentative de mot de passe, nous utilisons Fail2ban qui permet de black lister les IP ayant échouer trop de fois à la connexion 
- le service s'instale et s'active comme ca :  
  
   ```
   sudo apt install fail2ban
   service start fail2ban
### Parfeu 
Pour filtrer l'accès on a installé un Parfeu grâce à ufw
- le service s'active dès son installation avec :  
   
   ```
   sudo apt install ufw
   service ufw start