#La VIOP est vulnerable au attaque suivante: 

## Spam & DoS: 
  ### Risques:
  un attaquant generant du spam peu generer beaucoup de trafic inutile et meme faire cracher le service.

  ### Contre mesure:
  Installation de fail2ban sur le vps qui bloquera toute les requetes venant d'une ip si cette derniere tante d'etablir trop de connection. 

  ### mise en place:
  installer fail2ban sur le vps 
  `sudo apt install fail2ban`

   une fois fail2ban installer il faut le configurer pour cella nous allon modifier le fichier `/etc/fail2ban/jail.local` (il faut le crée si il n'existe pas) 
le fichier moddifier dois ressemble a ca:
`[DEFAULT]
bantime = 1d


[sshd]
enabled = true

[asterisk]
enabled = true
banaction = docker-action
action = %(action_)s`
noter que nous activons aussi fail2ban sur le ssh pour aussi le proterger de ce type d'attaque.
vu que notre service utilise docker il nous faut un fichier de configuration suplementaire : `/etc/fail2ban/action.d/docker-action.conf`
`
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
`
Pour finir il faut donner a fail2ban l'acces au log du service pour qu'il puisse les monitoré. Vu que notre service est conteneurisé il nous faut utiliser une volume pour exposé les logs.
` '/var/log/asterisk/messages:/var/log/asterisk/messages'`

## Snifing des communication:



