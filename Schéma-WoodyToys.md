## Schéma du réseau WoodyToys

![schema_archi_WoodyToys_1_1](https://user-images.githubusercontent.com/71373028/165080745-2fa08a86-bb2f-4f21-afe6-5d84432c1c8d.jpg)



Ce schéma est divisé en 3 zones ;  
-La DMZ (Demilitarized Zone) composé des services accessible de l'extérieur et l'intérieur du réseau  
-La Zone Interne composé des services internes du réseau  (uniquement accessible depuis l'intérieur)
-Le Lan composé des différents postes clients  


<br/>
Voici un tableau représentant l'adressage IP du réseau  

| DMZ |  192.168.0.0/24 |  
|---|---|
| SOA Externe | 192.168.0.1 |
| Serveur Web | 192.168.0.2 |
| Serveur Mail | 192.168.0.3 |
| Serveur VoiP | 192.168.0.4 |

| Zone Interne |  192.168.255.0/24 |  
|---|---|
| SOA Interne | 192.168.255.1 |
| Résolveur Interne | 192.168.255.2 |
| File Server | 192.168.255.3 |
| Database | 192.168.255.4 |

| LAN | |  
|---|---|
|  Direction | 192.168.1.0/24 |
|  Commerciaux | 192.168.2.0/24 |
|  Hangar | 192.168.3.0/24 |
|  Atelier | 192.168.4.0/24 |
|  Comptabilité | 192.168.5.0/24 |
|  Secrétariats | 192.168.6.0/24 |