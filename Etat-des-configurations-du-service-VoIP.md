# Etat de fonctionnement

Toutes les fonctionnalités ont été configurées ([Voir Configuration VoIP](https://github.com/TommyRiquet/Projet-Admin-II/tree/main/DMZ/VOIP)). 

Voici les fonctionnalités qui fonctionnent : 

- Installation d'asterisk
- Configuration des fichiers
- Cahier de charges : 
   - Appel de l'extérieur rediriger vers la secrétaire 
   - La secrétaire peut contacter tous le monde 
   - Le service comptable peut communiquer avec tout le monde sauf le directeur
   - Les commerciaux peuvent communiquer avec tout le monde sauf le directeur
   - Les appels vers la direction sont redirigés vers la secrétaire
   - Les ouvriers peuvent contacter les autres départements
   - Les employés ont une boite vocale

Exemple de l'Atelier qui appelle la secrétaire :  

<img src="https://user-images.githubusercontent.com/71312500/168658584-3f7a7d97-5342-4fe8-b42f-90ce637ec6ff.jpg" width="300px" />  
  
Sur l'ordinateur de la secrétaire :  
![image](https://user-images.githubusercontent.com/71312500/168658072-0c0b84b0-5024-4817-8ac7-511e3d97c76e.png)


## Organisation des fichiers  
Nous avons divisé la configuration en 4 fichiers :  
   - sip.conf
   - extensions.conf
   - voicemail.conf
   - users.conf  
Les fichiers sip.conf et users.conf peuvent être fusionnés en un seul fichier sip.conf mais nous trouvons que cette manière est beaucoup plus clair.  
Le fichier sip.conf contient les informations de base du service VoIP
Le fichier extensions.conf contient le plan de numérotation du serveur
Le fichier voicemail.conf contient des informations sur la configuration, ainsi que les différentes boite mail.  
Le fichier users.conf contient les différents utilisateurs, avec leurs informations tel que leurs mots de passe, ou le lien vers leurs boites mail
  
Nous avons décidé de ne pas modifier le fichier asterisk.conf car la configuration de base suffit à nos besoins.  


Ne fonctionnent pas :

-  L'entreprise a l'adresse « contact@l2-7.ephec-ti.be » comme adresse de contact
-  La communication avec n'importe adresse SIP publique.
