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

## Contre-mesures contrant les risques identifiés

## Choix des contre-mesures et justification. 

## Identification des risques résiduels (non-couverts par des contre-mesures)


# Contre-mesures mises en place

Liste des contre-mesures réellement mises en place sur les VPS et leur configuration (Fail2Ban, Firewall etc.) + état des lieux de leur fonctionnement.  

