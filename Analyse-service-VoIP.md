# Analyse du service VoIP

Responsable : [Louis]

Statut de l'étape : En cours

## Besoins techniques 
* Un serveur VoIP.
* Un plan d'adressage en téléphonie IP.
* Communication internes et externes vers l'entreprise à partir de tout type de terminal (Ordinateur, Téléphone,..).
* Une boite a message vocaux est disponible.
* Le plan d'addressage dois permetre la fussion du reseau avec celui d'une entreprise concurente rachtée sans demander de modification.
* possiblilitée d'ajouter des fonctionnalités supplémentaires comme de la vidéoconférence et permettre la communication à partir d'un téléphone ou d'une passerelle SIP vers la téléphonie traditionnelle.

## Identification et comparaison des solutions possibles

Lister les candidats répondant aux besoins techniques.  Décrire leurs spécificités, et les comparant sur base d'éléments étayés par des sources fiables (ex : si vous indiquez que tel logiciel est plus rapide que tel autre, fournissez une référence vers un benchmark comparatif). 

## Choix et justification d'une solution
### Descriptif des differentes solution disponible
* asterisk
Il est utiliser dans énormément de secteurs, Asterisk est un framework gratuit et open source permettant de mettre en place un réseau de communication Ip. Il utilise les hôtes comme serveurs de communication et construit ainsi les systèmes IP PBX, passerelle VoIP,... Contrairement à certains serveurs VoIP, celui-ci supporte toujours les communications analogique.
* Issabel
Issabel n'est pas uniquement un serveur VoIP gratuit open source mais incorpore egalement une base de donnée ,PBX et un serveur mail, Issabel est basé sur Asterisk. Il fournit également un outil de vidéoconférence appelé "Issabel Meet" et des intégrations CRM permettant un contact plus facile et efficace avec les clients.
* 3cx
3cx est un produit closed source et payant bien qu'offrant une periode gratuite d'un an et etant a un prix plutot faible. Il offre pas mal de fonctionalitée comme ces alternative opensource (communication crossplatform , PBX, ...).
## Schéma du réseau WoodyToys

<Lien permettant l'affichage du schéma global>

Présenter et justifier l'agencement des éléments de ce service spécifique dans le schéma réseau global de l'infrastructure telle qu'elle pourrait être déployée dans l'entreprise.  


## Liste des tâches

Présentation des tâches à effectuer pour configurer le service.  Le responsable de la configuration coche les cases réalisées au fur et à mesure de l'avancement.  

Ex : 

- [] Installer le serveur, 
- [] Limiter les requêtes aux clients internes
- [] Ecrire le fichier de zone
- [] Connecter la base de données au serveur web
- [] ... 
