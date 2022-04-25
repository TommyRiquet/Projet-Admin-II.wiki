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

* ### asterisk  
Il est utiliser dans énormément de secteurs, Asterisk est un framework gratuit et open source permettant de mettre en place un réseau de communication Ip. Il utilise les hôtes comme serveurs de communication et construit ainsi les systèmes IP PBX, passerelle VoIP,... Contrairement à certains serveurs VoIP, celui-ci supporte toujours les communications analogique.
* ### Issabel  
Issabel n'est pas uniquement un serveur VoIP gratuit open source mais incorpore egalement une base de donnée ,PBX et un serveur mail, Issabel est basé sur Asterisk. Il fournit également un outil de vidéoconférence appelé "Issabel Meet" et des intégrations CRM permettant un contact plus facile et efficace avec les clients.
* ### 3cx  
3cx est un produit closed source et payant bien qu'offrant une periode gratuite d'un an et etant a un prix plutot faible. Il offre pas mal de fonctionalitée comme ces alternative opensource (communication crossplatform , PBX, ...).


| Solution |  Prix |   Supporté sur |  Types de communication |   Fonctionnalités |  Avantages |   Désavantages |
|---  |---  |---  |---  |---  |---  |--- |
| Asterisk |	Logiciel libre |	Linux |	Vidéoconférence, messagerie SMS, transmission et réception de fax |	Interface web, Voicemail, supporte les softphones, transferts, enregistrements d'appels et est possible de passer par une application mobile |	Permet un accès au réseau VoIP à distance en connexion WiFi, Prise en charge de la plupart des terminaux, serveur de messages vocaux, Appel vidéo et audio |	Débit dépendant de la bande passante de la connexion internet |
| Issabel |  Logiciel libre |  Windows, MacOS et Linux |  fonctionnalités de « Call Center », appels audio et vidéoconférences	Conversion de fax à emails, supporte les softphones et possède un voicemail |  Activement en développement, Intégrations des CRM les plus utilisés, Outil de vidéoconférence |  Peu utilisé comparé aux autres serveurs VoIP, difficulté à trouver de la documentation |
| 3cx |  Logiciel propriétaire |  Windows, linux, macOS, Android, iOS, Web |  appels vidéos ou audios |  Softphones, files d'attente, intégration facebook et CRM |  fonctionnalité de cloud, simple d'installation et d'administration |  Le système d'abonnement peut devenir très vite coûteux selon le nombre d'employés |




## Choix et justification d'une solution
Apres une analyse aprofondie des differentes option qui s'offrai a nous, nous avons opté pour Asterisk qui reprend les critères demandés par notre client. Celui-ci permet la mise en place d'un serveur VoIP complet comprenant un accès réseau VoIP à distance et en interne, un serveur stockant les messages vocaux et mettant à disposition le choix entre des appels vidéos et audio. Le serveur supporte toujours les communications analogiques. De plus l'utilisation de l'interface web en tant que softphone est idéale pour la secrétaire et ce serveur VoIP lui permettra de pouvoir rediriger les appels destinés au directeur. Il existe également une application « Asterisk Connect » permettant de se connecter à Asterisk sur smartphone ce qui est indispensables pour les commerciaux lors de leurs déplacements. Contrairement à 3CX qui met en place un système d'abonnement par poste utilisateur, celui-ci est totalement gratuit, libre d'utilisation et possèdent une documentation et une communauté bien plus considérable comparé à Issabel, ce qui facilite la la configuration et la recherche d'informations, de plus contraitrement a Issabel Asterisk n'embarque pas de fonctionalitée qui nous seron superflue comme le mail.

## Schéma du réseau WoodyToys

[Schema reseau](https://github.com/TommyRiquet/Projet-Admin-II/wiki/Sch%C3%A9ma-WoodyToys)

Présenter et justifier l'agencement des éléments de ce service spécifique dans le schéma réseau global de l'infrastructure telle qu'elle pourrait être déployée dans l'entreprise.  


## Liste des tâches

Présentation des tâches à effectuer pour configurer le service.  Le responsable de la configuration coche les cases réalisées au fur et à mesure de l'avancement.  

En Interne : 
- [ ] Chaque employé a à disposition un identifiant SIP et possède une boite vocale.

- [ ] La communication entre services est fonctionnelle.

- [ ] Le directeur et la secrétaire peuvent appeler n'importe quel employé.

- [ ] Le service comptable doit disposer d'un numéro unique.

- [ ] Les appels extérieurs sont redirigés vers la secrétaire.

- [ ] Les appels vers la dirrection son rediriger vers la secrétaire.

En externe :
- [ ] L'entreprise a l'adresse « contact@l2-5.ephec-ti.be » comme identifiant SIP publique et permet la communication avec n'importe adresse SIP publique.

- [ ] Le directeur, la secrétaire, les services commerciaux et comptables doivent pouvoir joindre l'extérieur.

## Sources
https://fr.wikipedia.org/wiki/Asterisk_(logiciel)  
https://en.wikipedia.org/wiki/Issabel  
https://en.wikipedia.org/wiki/3CX  