# APPS

liste des apps déployées + manip a faire en plus si nécessaire

## keycloak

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

pour enregister les passkeys se co avec le compte user lan https://keycloak.lan/realms/lan/account/

On force l'auth en passwordless avec passkey :  
besoin de modifier dans l'authentification du realm l'entrée broswer (cookie -> idp redirector -> webauthn passwordless authenticator) pour prioriser le passwordless

On enregistre la passkey depuis le compte user du domaine lan.  
marche nativement sous windows  
sous Android besoin du support à la fois du navigateur et d'avoir un gestionnaire de mot de passe pour la stocker. Fin 2025 firefoxe les supporte enfin et keepassdx aussi

Pour utiliser des passkeys sous android besoin d'un paramétarge spécifique :  
Require discoverable credential -> yes  
    empêche l'enregistrement en locale de la passkey (cet appareil), mais celui ci ne marche pas (google password manager dit qu'aucune clef n'est dispo car justement pas discoverable...)

## ocis

owncloud version moderne, légère, écrite en go  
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

## searxng 

metamoteur de recherche

## navidrome

serveur de musique avec l'API subsonic (client symfonium sous android)

## paperless-ngx

Solution d'archivage de documents

créer le compte admin :  
python3 manage.py createsuperuser

## calibre-web-automated

bibliothèque en ligne (OPDS) (Librera FD sous Android)

## jellyfin

serveur multimédia (client Android Findroid)

## silverbullet

app pour prise de note, gestion de la connaissance, gestion de tâches...  
installable en PWA pour android

## ntfy

pub-sub notification service (notamment pour les alertes du daemon du ZFS)

## tailscale operator

installation par helm car manifest chargé (+ de 5200 lignes)

permet plein d'options de réseaux utile à travers le tailnet :  
    API server proxy  
    Egress  
    Ingress  
    Cross cluster  
    Cloud services  
    Subnet routers and exit nodes  
    App connector  
    Recorder nodes  
    Session recording  
    Operator resource customization  
    Troubleshooting  
    Multi-cluster ArgoCD

## technitium

blocking list : Hagezi multi pro ++  
upstream DOH (quad9) pour l'ECH   
caching

le service technitium est exposer depuis tailscale pour fournir directement les port 53 udp/tcp sans passer par l'ingress qui elle est plus faite pour du TLS offloading et routage

technitium est le global nameserver sous tailscale avec l'override des serveur DNS pour l'appliquer à toutes les machines du tailnet

pour les enregistremment DNS dans technitium on créer d'abord une zone primaire pour lan. Les enregistrement NS et SOA sont créer par défaut, il y a juste à ajouter des enregistrement A pour chaque nom sous lan pointant vers l'ip du server sous tailscale

## grist

tableur pour la compta

## redlib

frontend pour reddit (pour Android par PWA)