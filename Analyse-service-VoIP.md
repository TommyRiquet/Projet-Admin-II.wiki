# Analyse du service VoIP

Responsable : [Louis]

Statut de l'étape : En cours

## Besoins techniques 
* Un serveur VoIP.
* Un plan d'adressage en téléphonie IP.
* Communications internes et externes vers l'entreprise à partir de tout type de terminal (Ordinateur, Téléphone IP, Smartphone..).
* Une boîte à messages vocaux est disponible.
* Le plan d'addressage doit permettre la fusion du réseau avec celui d'une entreprise concurrente rachetée, et ce sans demander de modification.
* La possibilité d'ajouter des fonctionnalités supplémentaires comme de la vidéoconférence et de permettre la communication à partir d'un téléphone ou d'une passerelle SIP vers la téléphonie traditionnelle.

## Identification et comparaison des solutions possibles

* ### asterisk
Utilisé dans énormément de secteurs, Asterisk est un framework gratuit et open source permettant de mettre en place un réseau de communication IP. Il utilise les hôtes comme serveurs de communication et construit ainsi les systèmes IP PBX, passerelle VoIP,... Contrairement à certains serveurs VoIP, celui-ci supporte toujours les communications analogiques.
* ### Issabel  
Issabel n'est pas uniquement un serveur VoIP gratuit open source mais il incorpore également une base de donnée, un commutateur PBX et un serveur mail. Issabel basé sur Asterisk. Il fournit de plus un outil de vidéoconférence appelé "Issabel Meet" et des intégrations CRM permettant un contact plus facile et plus efficace avec les clients.
* ### 3cx  
3cx est un produit closed source et payant, bien qu'offrant une période gratuite d'un an et qu'exigeant un prix relativement faible. Il offre beaucoup de fonctionnalités comme ses alternatives opensource (communication crossplatform , PBX, ...).


| Solution |  Prix |   Supporté sur |  Types de communication |   Fonctionnalités |  Avantages |   Désavantages |
|---  |---  |---  |---  |---  |---  |--- |
| Asterisk |	Logiciel libre |	Linux |	Vidéoconférence, messagerie SMS, transmission et réception de fax |	Interface web, Voicemail, supporte les softphones, transferts et enregistrements d'appels, possibilité d'y accéder via une application mobile |	Permet un accès au réseau VoIP à distance en connexion WiFi, prise en charge de la plupart des terminaux, boîte vocale, appels vidéos et audios |	Débit dépendant de la bande passante de la connexion internet |
| Issabel |  Logiciel libre |  Windows, MacOS et Linux |  Fonctionnalités de « Call Center », appels audio et vidéoconférences |  Conversion de fax en emails, softphones et voicemail |  Activement en développement, intégration des CRM les plus utilisés, outils de vidéoconférence |  Peu utilisé comparé aux autres serveurs VoIP, documentation éparse |
| 3cx |  Logiciel propriétaire |  Windows, Linux, MacOS, Android, IOS, Web |  appels vidéos ou audios |  Softphones, files d'attente, intégration facebook et CRM |  Fonctionnalité de cloud, simple d'installation et d'administration |  Le système d'abonnement peut devenir très vite coûteux selon le nombre d'employés |




## Choix et justification d'une solution
Après une analyse approfondie des différentes options qui s'offraient à nous, nous avons opté pour Asterisk, qui reprend les critères demandés par notre client. Celui-ci permet la mise en place d'un serveur VoIP complet comprenant un accès réseau VoIP à distance et en interne, un serveur stockant les messages vocaux et mettant à disposition le choix entre des appels audios et/ou vidéos. Le serveur supporte toujours les communications analogiques.  De plus l'utilisation de l'interface web en tant que softphone est idéale pour la secrétaire et ce serveur VoIP lui permettra de pouvoir rediriger les appels destinés au directeur, par exemple. Il existe également une application « Asterisk Connect » permettant de se connecter à Asterisk sur smartphone, ce qui est indispensable pour les commerciaux lors de leurs déplacements.   Contrairement à 3CX qui met en place un système d'abonnement par poste utilisateur, celui-ci est totalement gratuit et libre d'utilisation. De plus, il possède une documentation et une communauté bien plus considérable comparées à celles d'Issabel, ce qui facilite la configuration et la recherche d'information. Enfin, contraitrement à Issabel, Asterisk n'embarque pas de fonctionnalités qui nous seront superflues, comme le mail.

## Schéma du réseau WoodyToys

[Schema reseau](https://github.com/TommyRiquet/Projet-Admin-II/wiki/Sch%C3%A9ma-WoodyToys)

Présenter et justifier l'agencement des éléments de ce service spécifique dans le schéma réseau global de l'infrastructure telle qu'elle pourrait être déployée dans l'entreprise.  

## Plan de numérotation :

|  Département | Numéro |
|--- |--- |
| Direction  | 50  |
| Secrétariat | 100 |
| Atelier | 150 |
| Hangar | 200 |
| Comptabilité poste commun |	250 |
| Comptabilité poste numéro 1 |	251 |
| Comptabilité poste numéro 2 |	252 |
| Commerciaux poste numéro 1 |	300 |
| Commerciaux poste numéro 2 |	301 |

50 -> 99 = Direction

100 -> 149 = Secrétariat

150 -> 199 = Atelier

200 -> 249 = Hangar

250 -> 299 = Comptabilité

300 -> 349 = Commerciaux

Le plan de numérotation est organisée de telle façon à avoir un numéro unique pour chaque poste. Chaque service a un maximum de 49 postes c'est à dire par exemple le service comptabilité est caractérisé par un numéro de 250 à 299 et à chaque nouveau poste, le numéro est incrémenté de 1.

## Liste des tâches

Présentation des tâches à effectuer pour configurer le service. Le responsable de la configuration coche les cases réalisées au fur et à mesure de l'avancement.  

En Interne : 
- [ ] Chaque employé.e a à disposition un identifiant SIP et possède une boite vocale.

- [ ] La communication entre les services est fonctionnelle.

- [ ] Le directeur et la secrétaire peuvent appeler n'importe quel employé.e.

- [ ] Le service comptable dispose d'un numéro unique.

- [ ] Les appels extérieurs sont automatiquement redirigés vers la secrétaire.

- [ ] Les appels vers la direction (internes ou externes) sont redirigés vers la secrétaire.

En externe :
- [ ] L'entreprise possède l'adresse « contact@l2-5.ephec-ti.be » comme identifiant SIP publique et celle-ci permet la communication avec n'importe quelle adresse SIP publique.

- [ ] Le directeur, la secrétaire, les services commerciaux et les comptables doivent pouvoir joindre l'extérieur.

## Sources
https://fr.wikipedia.org/wiki/Asterisk_(logiciel)  
https://en.wikipedia.org/wiki/Issabel  
https://en.wikipedia.org/wiki/3CX