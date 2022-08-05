# Modélisation du réseau

le réseau Woodytoys est mis en place sur un seul VPS, les différentes zones sont crées grâce à des réseaux docker. 
Nous avons décidé de n'utiliser qu'un seul serveur pour faciliter la maintenance, de plus cela nous évite du trafic réseau entre les serveurs .
## Inconvénient de notre choix
Avoir tout les services sur un seul serveur représente aussi un gros inconvénient, si le serveur tombe tout les services tombent avec 
## Docker
Tout les services possèdent leurs propre conteneur docker .
#Subnets
## Zone Interne

192.168.255.0/24

* SOA interne : 192.168.255.1
* Resolver : 192.168.255.2
* File server: 192.168.255.3

## DMZ

192.168.0.0/24

* SOA externe : 192.168.0.1
* WEB: 192.168.0.2
* MAIL: 192.168.0.3
* VOIP: 192.168.0.4

## User

pour la zone utilisateur nous avons décidé d'attribuer un ensemble de sous-réseaux, chacun correspondant à un département, les postes de ces départements se voient attribuer une IP de manière séquentielle 1->254 (255 pour la gateway)

* Direction : 192.168.1.0/24 
* Commerciaux : 192.168.2.0/24
* Hangar : 192.168.3.0/24
* Atelier : 192.168.4.0/24
* Compta : 192.168.5.0/24
* Secrétariat : 192.168.6.0/24



# Schéma du prototype


![Diagramme prototype drawio](https://user-images.githubusercontent.com/62942458/182823976-e4783885-6145-43d6-967e-8947b1bfad6c.png)


