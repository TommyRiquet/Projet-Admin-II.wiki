# Modélisation du réseau

le réseau Woodytoys est mis en place sur un seul vps , les différentes zones sont crée grâce a des réseaux docker. 
Nous avons decider de n'utiliser qu'un seul seveur pour facilité la maintenance , de plus cela nous evite du trafic reseau entre les seveurs .
## Inconvegnient de notre choix
Avoir tout les services sur un seul serveur represente aussi un gros inconvegnient, si le serveur tombe tout les services tombent avec 
## Docker
Tout les services possede leurs propre conteneur docker .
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

pour la zone utilisateur nous avons décidé d'attribuer un ensemble de sous réseaux chacun correspondant a un département les postes de ces départements ce vois attribuer une IP de manière séquentielle 1->254 (255 pour la gateway)

* Direction : 192.168.1.0/24 
* Commerciaux : 192.168.2.0/24
* Hangar : 192.168.3.0/24
* Atelier : 192.168.4.0/24
* Compta : 192.168.5.0/24
* Secrétariat : 192.168.6.0/24



# Schéma du prototype

![Untitled Diagram (version 34)](https://user-images.githubusercontent.com/71312500/165514822-d9fbaa3a-f0f5-4182-b11a-c10a938e6da4.jpg)

