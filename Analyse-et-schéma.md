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
![shemaProto](https://user-images.githubusercontent.com/62942458/187392613-601c9445-6fab-4444-ad3c-cfc97b29709c.png)

# Adéquation avec le réseau réel.
Si ce prototype devait réelement être déployer dans une entreprise, les differents servises devraient être déplacé dans des machines virtuelle ou physique au lieus de docker et les postes de travail simulé remplacer par des postes réel.     
Nous risquons aussi de devoir modifier certaine configuration pour tenir compte d'incompatibilité matierielle.     
Simuler nos service nous donne l'avantage de na pas tennir compte deces incompatibilité. De plus il y aurra plus de postes pour les differents employer que simuler ici.    
Dans un cas concret il faut aussi moddifier le nom de dommaine et toute les reference qui y sont faite dans les configuration affin de le remplacer par celui de l'entreprise. Il faudra aussi regénérer les certificas SSL avec ce nouveau nom de dommaine.  

