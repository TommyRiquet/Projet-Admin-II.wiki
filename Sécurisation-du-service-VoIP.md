# La VIOP est vulnérable au attaque suivante: 

## Spam & DoS: 
  ### Risques:
  Un attaquant générant du spam peut générer beaucoup de trafic inutile et même faire cracher le service.

  ### Contre mesure:
  Installation de fail2ban sur le VPS qui bloquera toutes les requêtes venant d'une IP si cette dernière tante d'établir trop de connections. 

  ### mise en place:
  installer fail2ban sur le VPS
  `sudo apt install fail2ban`

   une fois fail2ban installé il faut le configurer pour cela nous allons modifier le fichier `/etc/fail2ban/jail.local` (il faut le créer si il n'existe pas) 
le fichier modifié doit ressemblé à ça: 
```[DEFAULT]
bantime = 1d


[sshd]
enabled = true

[asterisk]
enabled = true
banaction = docker-action
action = %(action_)s
```

 Noter que nous activons aussi fail2ban sur le SSH pour aussi le protéger de ce type d'attaque.
 vu que notre service utilise docker il nous faut un fichier de configuration supplémentaire : `/etc/fail2ban/action.d/docker-action.conf`

```
[Definition]
 
actionstart = iptables -N f2b-wplogin
              iptables -A f2b-wplogin -j RETURN
              iptables -I FORWARD -j f2b-wplogin
 
actionstop = iptables -D FORWARD -j f2b-wplogin
             iptables -F f2b-wplogin
             iptables -X f2b-wplogin
 
actioncheck = iptables -n -L FORWARD | grep -q 'f2b-wplogin[ \t]'
 
actionban = iptables -I f2b-wplogin 1 -s <ip> -j DROP
 
actionunban = iptables -D f2b-wplogin -s <ip> -j DROP
```

 Pour finir il faut donner a fail2ban l'accès au log du service pour qu'il puisse les monitorer. Vu que notre service est conteneurisé il nous faut 
 utiliser une volume pour exposer les logs.
`'/var/log/asterisk/messages:/var/log/asterisk/messages'`

## Snifing des communications:

### Risques: 
   Un attaquant pourrait intercepter un appel et obtenir des informations confidentielles.

### Contre-mesures:
 Pour contrer ces attaques nous allons chiffrer les communications.

Pour cela il suffit d'activer le chiffrement dans le fichier `sip.conf`
```
tlsenable=yes
tlsbindaddr=0.0.0.0
tlscertfile=/etc/asterisk/keys/asterisk.pem
tlscafile=/etc/asterisk/keys/ca.crt
```
Il nous faut aussi générer des certificats pour cela nous utilisons un script fourni par Asterix  (http://downloads.asterisk.org/pub/telephony/asterisk/asterisk-16-current.tar.gz)
`./contrib/scripts/ast_tls_cert -C pbx.l2-7.ephec-ti.be -O "Woodytoys" -d /etc/asterisk/keys -b 2048`

Une fois le TLS activé il nous faut aussi spécifier le transport TLS pour les utilisateurs en ajoutant `transport=tls`
```
[compta]
type=peer
secret=COmpt4bilité ;ce mot de passe n'est pas sécurisé
host=dynamic
context=local
dtmfmode=rfc2833
disallow=all
allow=g722
transport=tls
```

Il nous faut aussi modifier le fichier sip.conf et y ajouter ces lignes à la section [general]

``` 
[general]
... 
context=bogus 
allowguest=no 
alwaysauthreject=yes 
... 
```

Il faut aussi définir le contexte `bogus` comme vide pour empêcher au attaquant de connaitre les extensions installées et de créer des comptes anonymes.

## Usurpation d'utilisateurs:
### risque: 
L'attaquant peu ce faire passer pour un employer de l'entreprise en prenant le contrôle d'un compte utilisateur. 
### contre mesure : 
Les comptes utilisateurs utilisent des mots de passe forts et ces derniers sont changés régulièrement. 




# Sources 
"Secure Calling Tutorial - Asterisk Project - Asterisk Project Wiki". Wiki.Asterisk.Org, 2022, https://wiki.asterisk.org/wiki/display/AST/Secure+Calling+Tutorial. Accessed 10 July 2022.

"How To Protect SSH With Fail2ban On Ubuntu 14.04 | Digitalocean". Digitalocean.Com, 2022, https://www.digitalocean.com/community/tutorials/how-to-protect-ssh-with-fail2ban-on-ubuntu-14-04. Accessed 10 July 2022.

"Install and configure Fail2ban with Docker" https://www.the-lazy-dev.com/en/install-fail2ban-with-docker/ Accessed 10 July 2022.

"Sécurité Pour Asterisk - Telium". Telium, 2022, https://telium.io/fr/securite-pour-asterisk/. Accessed 10 July 2022.
