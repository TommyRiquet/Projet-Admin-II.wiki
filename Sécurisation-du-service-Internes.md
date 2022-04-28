## SOA Interne 
* Identification des risques
  - DNS Cache poisonning : empoissonnement du cache DNS avec de fausses informations pour rediriger les utilisateurs vers de mauvais sites web
  - Attaque par déni de services  : DDOS ou DOS , saturer de requête le service pour empêcher les vrais utilisateurs de pouvoir l'utiliser

* Contre-mesures contrant les risques identifiés
  - Utilisation de DNSSEC 

* Choix des contre-mesures et justification.
  - Mise en place de DNSSEC : Il s'agit de la méthode la plus commune et la plus simple de sécuriser un service DNS. DNSSEC permet l'authentification et l'encryptions par clé publique/privée des informations DNS, ce qui empêche les personnes malveillantes d'empoissonner le cache DNS.

* Identification des risques résiduels (non-couverts par des contre-mesures)
  
## Résolveur 
* Identification des risques
  - DNS Spoofing : usurpation d'identité pour rediriger les requêtes vers un résolveur malicieux 

* Contre-mesures contrant les risques identifiés
  - Utilisation de DNSSEC 

* Choix des contre-mesures et justification.
  - Mise en place de DNSSEC : Il s'agit de la méthode la plus commune et la plus simple de sécuriser un service DNS. DNSSEC permet l'authentification et l'encryptions par clé publique/privée des informations DNS, ce qui empêche les personnes malveillantes d'usurper l'identité d'un résolveur pour rediriger les requêtes. 

* Identification des risques résiduels (non-couverts par des contre-mesures)
  
## Serveur de fichiers  
* Identification des risques

* Contre-mesures contrant les risques identifiés

* Choix des contre-mesures et justification.
  
* Identification des risques résiduels (non-couverts par des contre-mesures)
  