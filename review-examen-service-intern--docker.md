# Appel des services interne
Afin de pouvoir accéder au service interne depuis un poste client en passant par le resolver, j'ai commencé par indiquer sur mon poste client l'adresse du resolver à qui il devait envoyer sa requête. Dans le resolver, dans les fichier named.conf.local j'ai indiqué au resolver qu'il devait forwarder ce qu'il recevait vers l'adresse 172.17.0.5 qui se trouve être l'adresse du SOA interne.  

![Capture d’écran 2022-06-14 161700](https://user-images.githubusercontent.com/71373028/173602864-58cd530f-5f72-4dac-8b8c-cb3c291986fb.jpg)

# Revers dns
Nous avons créé dans le dns interne un fichier de zone qui nous permet de transformer une adresse ip reçu en son service associer. Nous avons donc dans le dns un nouveau fichier de zone qui reprend les différentes adresses, une nouvelle zone qui nous indique le chemin vers ce fichier de zone et enfin dans le resolver une dernière zone qui forwarde les requêtes revers vers le dns
![Capture d’écran 2022-06-14 162239](https://user-images.githubusercontent.com/71373028/173602844-66ffec1f-1226-4ea4-b667-9964dbd92a3c.jpg)

# Commande docker 
Pour créer et utiliser les containers nous avons : 
- tout d'abord créer des images de nos service grâce à : 
  - docker build . -t <nom_image>
- quand elle est créé on crée le container qui va la contenir avec : 
  - docker run --name <nom_container> -d <nom_image> 
- une fois le container lancer on y accède via : 
  - docker exec -it <nom_container> /bin/bash 


