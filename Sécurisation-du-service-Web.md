# Les Risques
* Attaque par déni de service ou déni de service distribué
Une attaque par déni de service a pour but de surcharger de fausses requêtes une infrastructure afin de la rendre indisponible pour les clients réels 
* Injection SQL
Une attaque par injection SQL vise à introduire du code malicieux dans une requête liée à la base de données pour exécuter ce dernier sur la base de données 
* Man in the middle
Dans une attaque "Man in the middle" le pirate se place entre le client et le serveur et relaie les données tout en les lisant

# Contre-mesures contrant les risques identifiés

## Injection SQL
Il suffit simplement de formater toute les données entrées par des utilisateurs en temps que chaine de caractères pour qu'elles ne soient pas interprétées par la DB.  
Dans notre cas PDO s'en charge grâce à ces lignes de code:
``` 
$requete_insertion = $bdd -> prepare('INSERT INTO Produits(nomProduit, prodPrix) VALUES (:nomProduit_param, :prodPrix_param)');
$requete_insertion->execute(array(
			'nomProduit_param' => $_POST["nomDuProduit"],
			'prodPrix_param' => $_POST["prixDuProduit"]
		));
```  
## Man in the middle 
Pour se protéger des attaques de ce type il suffit d'utiliser l'https au lieux de l'http
Il faut tout d'abord ajouter le module SSL à Apache : 
`RUN a2enmod ssl`
Pour cela on génère des certificats et des clés pour chaque site avec la commande:
`sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout www.key -out www.crt`

Il suffit alors de modifier les configurations en dupliquant le Virtual host.  
Une fois dupliqué il suffit de changer le port de 80 à 443, d'activer SSL et d'ajouter l'emplacement des certificats grâce à ces lignes de code :
```
SSLEngine on
SSLCertificateFile /etc/apache2/ssl/b2b/b2b.crt
SSLCertificateKeyFile /etc/apache2/ssl/b2b/b2b.key
```
Pour une protection complète il suffit de rediriger les utilisateurs en http vers l'https.   
Cela est fait avec le module rewrite qui est installé avec la commande suivante : 
`RUN a2enmod rewrite`.  
Aux configurations des Virtual host en http on ajoute ensuite 
```
RewriteEngine on
RewriteCond %{HTTPS} !=on
RewriteRule ^/?(.*) https://%{SERVER_NAME}/$1 [R=301,L]

<Directory /var/www/html/WoodyToys/b2b>
      Options -Indexes +FollowSymLinks
      # .htaccess config
      AllowOverride All
</Directory>

``` 

## Déni de service 
Les attaques par déni de service (surtout distribuées) sont les plus compliquées à contrer c'est pour cela que nous allons utiliser un service de Cloudflare qui limitera le trafic sur notre site via une file d'attente. 
