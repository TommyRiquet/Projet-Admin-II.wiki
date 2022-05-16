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
Logiciel Libre utilisé par un grand nombre d'entreprises, possède entre autres des fonctionnalité de messagerie vocale, de files d'attente et de redistribution d'appel. Grâce à sa nature modulaire, il est simple de lui ajouter des modules supplémentaires, comme celui pour la vidéoconference par exemple. De plus, si le module désiré ne convient pas, il est toujours possible de recompiler les sources.

* ### Issabel  
Issabel est un logiciel de VOIP opensource qui offre une interface web afin de faciliter la configuration. Il est basé sur Asterisk et offre un nombre de fonctionnalités suplémentaires, comme les messages instantannés et un service d'email.

* ### 3CX  
3CX est un logiciel propriétaire et payant. Il propose toutes les fontionnalités standardes d'un logiciel de VOIP et offre également une très bonne intégration avec des CRM. Malgré la nature payante du produit, une période d'essai d'un an gratuite est disponible. Les serveur 3CX sont compatibles à la fois avec Linux et avec Windows.

Après une analyse approfondie des différentes options qui s'offraient à nous, nous avons opté pour Asterisk, qui reprend les critères demandés par notre client. Celui-ci permet le déploiement d'un serveur VoIP accessible à l'extérieur et à l'intérieur de l'entreprise. Asterisk nous permet de mettre en place une boîte vocale ainsi qu'un système d'appel audio et vidéo. Grâce à l'interface web utilisée en tant que softphone, la secrétaire pourra facilement regdiriger les appels vers la direction par exemple. Une application mobile est aussi disponible : « Asterisk Connect ». Elle permet d'utiliser un smartphone pour se connecter à Asterisk, indispensable pour l'equipe commerciale lors de leurs déplacements. Contrairement à 3CX qui nécessite un abonnement par poste, Asterisk est totalement gratuit et libre d'utilisation. De plus, sa documentation et sa communauté sont bien plus considérables comparées à celles de 3CX et d'Issabel. Cette documentation et cette communautée peuvent s'avérer très utliles lors de la configuration et de la maintenance du serveur. Enfin, contrairement à Issabel, Asterisk n'embarque pas de fonctionnalités qui nous seront superflues, comme le mail.



| Solution |  Prix |   Supporté sur |  Types de communication |   Fonctionnalités |  Avantages |   Désavantages |
|---  |---  |---  |---  |---  |---  |--- |
| Asterisk |	Logiciel libre |	Linux |	Vidéoconférence, messagerie SMS, transmission et réception de fax |	Interface web, Voicemail, supporte les softphones, transferts et enregistrements d'appels, possibilité d'y accéder via une application mobile |	Permet un accès au réseau VoIP à distance en connexion WiFi, prise en charge de la plupart des terminaux, boîte vocale, appels vidéos et audios |	Débit dépendant de la bande passante de la connexion internet |
| Issabel |  Logiciel libre |  Windows, MacOS et Linux |  Fonctionnalités de « Call Center », appels audio et vidéoconférences |  Conversion de fax en emails, softphones et voicemail |  Activement en développement, intégration des CRM les plus utilisés, outils de vidéoconférence |  Peu utilisé comparé aux autres serveurs VoIP, documentation éparse |
| 3cx |  Logiciel propriétaire |  Windows, Linux, MacOS, Android, IOS, Web |  appels vidéos ou audios |  Softphones, files d'attente, intégration facebook et CRM |  Fonctionnalité de cloud, simple d'installation et d'administration |  Le système d'abonnement peut devenir très vite coûteux selon le nombre d'employés |




## Choix et justification d'une solution
Après une analyse approfondie des différentes options qui s'offraient à nous, nous avons opté pour Asterisk, qui reprend les critères demandés par notre client.Celui-ci permet le deployment d'un serveur VoIP accessible a l'exterieur et a l'interieur de l'entreprise. Asterisk nous permet de mettre en place une boite vocale et un systeme d'appel audio et video. Grace a l'interface web en tant que softphone la secretaire pouras facilement regdiriger les appel vers la dirrection par exemple.Un application mobile est aussi disponnible « Asterisk Connect » elle permet d'utiliser un smartphone pour ce connecter a Asterisk, indispensable pour l'euipe commerciale lors de leurs déplacements. Contrairement à 3CX qui necessite un abonnement par poste, Asterisk est totalement gratuit et libre d'utilisation. De plus, Sa documentation et sa communauté est bien plus considérable comparées à celles de 3cx et d'Issabel, documentation et communautée qui peuvent s'averer tres utliles lors de la configuration et de la maintenance du serveur. Enfin, contraitrement à Issabel, Asterisk n'embarque pas de fonctionnalités qui nous seront superflues, comme le mail.

## Schéma du réseau WoodyToys

[Schema reseau](https://github.com/TommyRiquet/Projet-Admin-II/wiki/Sch%C3%A9ma-WoodyToys)

Présenter et justifier l'agencement des éléments de ce service spécifique dans le schéma réseau global de l'infrastructure telle qu'elle pourrait être déployée dans l'entreprise.  

## Plan de numérotation :

|  Département | Numéro |
|--- |--- |
| Direction  | 50 -> 99  |
| Secrétariat | 100 -> 149 |
| Atelier | 150 -> 199 |
| Hangar | 200 -> 249 |
| Comptabilité poste commun |	250 |
| Comptabilité poste numéro 1 |	251 |
| Comptabilité poste numéro 2 |	252 -> 299|
| Commerciaux poste numéro 1 |	300 |
| Commerciaux poste numéro 2 |	301 -> 349 |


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
- [ ] L'entreprise possède l'adresse « contact@l2-7.ephec-ti.be » comme identifiant SIP publique et celle-ci permet la communication avec n'importe quelle adresse SIP publique.

- [ ] Le directeur, la secrétaire, les services commerciaux et les comptables doivent pouvoir joindre l'extérieur.

## Sources
https://fr.wikipedia.org/wiki/Asterisk_(logiciel)  
https://en.wikipedia.org/wiki/Issabel  
https://en.wikipedia.org/wiki/3CX