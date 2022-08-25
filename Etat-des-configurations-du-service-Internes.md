# Etat de fonctionnement

Toutes les fonctionnalités décrites [ici](https://github.com/TommyRiquet/Projet-Admin-II/wiki/Analyse-service-Internes) ont été implémenté. 

Voici les fonctionnalités qui fonctionnent : 

- le SOA interne :
   - pour les options 
   - ```
     options {
        directory "/var/cache/bind";

        // Configure the IPs to listen on here.
        listen-on { any; };
        listen-on-v6 { any; };
        // Accept queries from those sources
        allow-query {
                172.17.0.4;
                172.17.0.5;
                172.17.0.6;
                172.17.0.7;
                172.17.0.8;
        };

        // SOA do not accept recursive requests
        allow-recursion {
           none;
        };
        recursion no;
        
        pid-file "/var/run/named/named.pid";
        allow-transfer { none; };
        dnssec-enable no;
        dnssec-validation no;
     };
   - Pour la zone interne 
   - ```
     zone "internl2-7.ephec-ti.be"{

        type master;
        file "/etc/bind/db.internl2-7.ephec-ti.be";
     }; 
   - Et le fichier de zone 
   - ```
     $TTL 86400 ; 1 day
     $ORIGIN l2-7.ephec-ti.be.; SOA

     @           IN      SOA     ns.internl2-7.ephec-ti.be.     admin.l2-7.ephec-ti.be. (
                                    2017060101  ; serial
                                    86400       ; refesh (1 day)
                                    3600        ; retry (1 hour)
                                    3600000     ; expire (41 days)
                                    3600        ; minimun (1 hour)
     )
     @           IN      NS      ns.l2-7.ephec-ti.be.
                MX      10      mail
            
     ns              IN      A        172.17.0.5
     resolv          IN      A        172.17.0.5
     file            IN      A        172.17.0.5
   - le fichier reverse
   - ```
     $ORIGIN 0.17.172.in-addr.arpa.
     $TTL 86400
     @               IN     SOA      ns.internl2-7.ephec-ti.be.     contact.l2-7.ephec-ti.be. (
                                     2001062501 ; 
                                     21600      ; 
                                     3600       ; 
                                     604800     ; 
                                     86400 )    ; 

     @       IN     NS         ns.internl2-7.ephec-ti.be. ;

     7        PTR        resolv.intranet.ephec-ti.be.
     5        PTR        ns.intranet.ephec-ti.be.
     6        PTR        file.intranet.ephec-ti.be.

- Ensuite le resolver : 
   - les options 
   - ```
     options {
        directory "/var/cache/bind";

        // Configure the IPs to listen on here.
        listen-on { any; };
        listen-on-v6 { any; };
        // Accept queries from those sources
        allow-query {
                172.17.0.4;
                172.17.0.5;
                172.17.0.6;
                172.17.0.7;
                172.17.0.8;
        };

       allow-recursion {
                172.17.0.4;
                172.17.0.5;
                172.17.0.6;
                172.17.0.7;
                172.17.0.8;
        };
        recursion yes;
        
        pid-file "/var/run/named/named.pid";
        allow-transfer { none; };
        dnssec-enable no;
        dnssec-validation no;
     };
- Et enfin le server file avec Samba : 
   - le fichier smb.conf
   - ```
     [global]
        server string = File Server
        workgroup = SAMBA
        security = user
        server role= standalone server
        map to guest = Bad User
        include = /etc/samba/shares.conf
        usershare allow guests = yes
        hosts allow = 192.168.0.0/16
        hosts deny = 0.0.0.0/0
        log file = /var/log/samba/log.%m
   - le fichier share.conf 
   - ```
     [Public Files]
     path = /share/public_files
     force user = smbuser
     force group = smbgroup
     create mask = 0664
     force create mode = 0664
     directory mask = 0775
     force directory mask = 0775
     public = yes
     writable = yes

     [Protected Files]
     path = /share/private_files
     force user = smbuser
     force group = smbgroup
     create mask = 0664
     force create mode = 0664
     directory mask = 0775
     force directory mask = 0775
     public = yes
     writable = no
- L'installation des différentes configuration a été réaliser grâce à docker : 
  - `docker build . -t <nom image>` réaliser dans le dossier contenant le dockerfile
  - `docker run --name <nom image> -d (-p <port> (si il y en a à préciser) <nom container>` pour créer les différents container utilisé 
  - `docker exec -it <nom container> /bin/bash` pour rentrer dans le container et modifier certain fichier si besoin 