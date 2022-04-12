# Organisation des configurations 

Les fichiers de configuration du service A se trouvent ici (lien vers le répertoire github correspondant). 

Ils ont organisés de la manière suivante : 

- Le service principal est configuré dans le fichier DNS/config/named.conf
- les record sont defini dans le fichier DNS/conf/db.l2-7.ephec-ti.be

# Maintenance

## Procédure pour mettre à jour le(s) logiciel(s) serveur

 -# apt update && apt upgrade -y 


## Procédure en cas d'ajout d'une nouvelle page web

ajouter le record dans le fichier DNS/conf/db.l2-7.ephec-ti.be et recrée l'image puis relancer le container 

# Troubleshooting

## Procédures et collecte d'information

En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug : 

- Logs : Fichiers /X/Y/logs.log
- Procédure de test 1 : nslookup <nom de domaine>
- Procédure de test 2 : dig [server] [name] [type]

## Erreurs fréquentes

- Oubli de la configuration des ports UDP => le service n'est pas joignable
- Mauvais mapping de port a l'execution du container  => le service n'est pas joignable





