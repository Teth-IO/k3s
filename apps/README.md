liste des apps déployées + manip a faire en plus si nécessaire

# calibre

calibre-web-automated est bibliothèque self-hosted accéssible par web et OPDS (pour app comme Librera FD sous Android)  
OIDC : https://github.com/crocodilestick/Calibre-Web-Automated/wiki/OAuth-Configuration

# gitea

voir README principale  
Concernant le runner sous kubernetes il y a l'approche Docker out of Docker et l'approche Docker in Docker (dind)  
En dind le conteneur à docker en lui même et à besoin d'un securityContext privileged pour accéder à certaines options du kernel.  
En docker out of docker il faut que l'hôte ai docker d'installer et ensuite exposer son socker au conteneur. Ici les conteneur créer par action gitea seront porté par l'hôte et non pas par le runner comme dans le dind.  

Il y a aussi l'approche native qui consiste a directement faire porter les actions par kubernetes lui même plutôt que par docker (n'existe pas pour gitea).  
Ici on est en docker out of docker comme l'installation dind ne marche plus (dockerd se plein du manque de privilège alors que le conteneur était bien privileged...).  

2 choses sur sont paramétrage :  
Il faut mapper dans chaque job le pem avec `GITEA_RUNNER_JOB_CONTAINER_OPTIONS="-e RUNNER_TEMP=/tmp --mount type=bind,source=/etc/ssl/certs/lan.pem,target=/etc/ssl/certs/lan.pem,readonly"` pour que les conteneur que l'on pull puissent travailler avec le dépôt git.  
En dind il faut donc que le runner ait le pem dans `/etc/ssl/certs/lan.pem` pour le mapper aux job, en docker out of docker c'est l'hôte (le server qui doit l'avoir à cet endroit)
Côté réseau il faut que le docker network soit sur host (pas défaut en bridge) pour bénéficier des hostfile `GITEA_RUNNER_JOB_CONTAINER_NETWORK="host"` et donc avoir un DNS fonctionnel.

# keycloak

Solution de SSO pour centraliser la gestion des identités et gestion d'accès, permet la customisation des flux d'authentification et d'utiliser des méthodes modernes (passwordless)

realm lan  
créer les clients :  
ocis web : ocis  
desktop : xdXOt13JKxym1B1QcEncf2XDkLAexMBFwiT9j6EfhhHFJhs2KM9jbjTmf8JBXE69  
android : e4rAsNUSIUs0lF4nbv9FmCeUkTlV9GdgTLDH1b5uie7syb90SzEVrbN7HIpmWJeD  
paperless web : paperless

Access settings :  
Root URL : https://owncloud.lan/*

Redirect URIs :  
web : https://owncloud.lan/*  
Desktop : http://127.0.0.1  
Android : oc://android.owncloud.com

Web origins : *

Capability config :  
toutes les Authentication flow cochables

pour enregister les passkeys se co avec le compte user pour le realm lan https://keycloak.lan/realms/lan/account/

ensuite besoin d'activer le support des passkeys sous Authentication → Policies -> WebAuthn Passwordless Policy (keycloak 26.4, avant ça il fallait un flow d'authentification à part qui l'incluait)

# owncloud

owncloud ocis, version moderne, légère, écrite en go  
app android pas top mais installable en PWA

Besoin d'un Content Security Policy (CSP) dans ocis-config pour autoriser Collabora et keycloak

cat << EOF > csp.yaml  
directives:  
  child-src:  
    - '''self'''  
  connect-src:  
    - '''self'''  
    - 'blob:'  
    - 'https://keycloak.lan'  
  default-src:  
    - '''none'''  
  font-src:  
    - '''self'''  
  frame-ancestors:  
    - '''self'''  
  frame-src:  
    - '''self'''  
    - 'blob:'  
    - 'https://embed.diagrams.net/'  
    # This is needed for the external-sites web extension when embedding sites  
    - 'https://docs.opencloud.eu'  
  img-src:  
    - '''self'''  
    - 'data:'  
    - 'blob:'  
    - 'https://raw.githubusercontent.com/opencloud-eu/awesome-apps/'  
  manifest-src:  
    - '''self'''  
  media-src:  
    - '''self'''  
  object-src:  
    - '''self'''   
    - 'blob:'  
  script-src:  
    - '''self'''  
    - '''unsafe-inline'''  
  style-src:  
    - '''self'''  
    - '''unsafe-inline'''  
EOF

# navidrome

serveur de musique avec l'API subsonic (client symfonium sous android)

# paperless-ngx

Solution d'archivage de documents

créer le compte admin :  
python3 manage.py createsuperuser

# jellyfin

serveur multimédia (client Android Findroid)

# technitium

blocking list : Hagezi multi pro ++  
upstream DOH (quad9) pour l'ECH   
caching

le service technitium est exposer depuis tailscale pour fournir directement les port 53 udp/tcp sans passer par l'ingress qui elle est plus faite pour du TLS offloading et routage

technitium est le global nameserver sous tailscale avec l'override des serveur DNS pour l'appliquer à toutes les machines du tailnet

pour les enregistremment DNS dans technitium on créer d'abord une zone primaire pour lan. Les enregistrement NS et SOA sont créer par défaut, il y a juste à ajouter des enregistrement A pour chaque nom sous lan pointant vers l'ip du server sous tailscale

# grist

tableur pour la compta

# alternative youtube

youtube est devenu une poubelle au fil des annees (bel exemple d'enshittification) sans laisser la possibilitee aux utilisateurs d'ajuster leur experience :
  - perte du dislike count, ce qui empeche de savoir si on a atterie sur une video de mauvaise qualite
  - auto stop de la lecture passe un temps
  - short qui pollue les recherche et feed
  - feed qui n'est plus chronologique mais par popularite
  - traduction des titres et de l'audio par IA
on peut se prendre la tete et resoudre une partie des ces probleme avec ublock et une extension pour la traduction ou self-host une frontend altenative  
Il y a quelques solutions hebergeable, ici piped

# note sur les permissions
par defaut k3s vas ajuster les permissions necessaire du dossier de destination mais pas forcement en cas de migration  
tout les container fonctionne avec le user 1000 sauf pg qui est en 70  
chown -R 1000:1000 *; chown -R 70:70 pg
