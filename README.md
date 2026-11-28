# K3S

IaC (Infrastructure as Code)  
GitOps avec fluxcd  
Stockage en local path vers un pool ZFS chiffré  
Gestion des secrets avec SOPS  
propre CA et zone DNS  
Supervision par headlamp  
MAJ auto des déploiement par renovate  

## Stockage

on est ici sous un cluster d'un noeud donc pas de volume distribués  
par défaut kubernetes marche avec des volumes  
ici on preferera des volumes en localPath qui pointe vers le stockage en raid de notre server  
les helm vont créer des pvc qui avec local-path-provisioner de k3s irront par défaut sous /var/lib/rancher/k3s/storage  
on peut modifier le chemin dans la ConfigMap local-path-config (voir dossier config)  

## Certificat Authority

créer la key :  
`openssl genrsa -out lan.key 4096`  
créer le root certificate (le common name indique le domaine sous lequel on signe, ici lan)   
le root certificate (lan.pem) est à installer sur toutes les machines qui ont besoin d'accéder aux services lan  
Dans le respect de la RFC 5280 (notamment vérifier par python 3.13) les certificats d'autorité de certifications doivent avoir leur key usage de définit au minimum sur keyCertSign (Signing certificates) et cRLSign (Signing blacklists)  

`openssl req -x509 -new -nodes -key lan.key -sha256 -days 3650 -out lan.pem -subj "/CN=lan" -addext "keyUsage = cRLSign, keyCertSign"`

Pour chaque app création d'un certif signé par lan.  
Exemple pour gitea :

créer la clef privé du website :  
`openssl genrsa -out gitea.lan.key 4096`

créer le csr (common name = server hostname = gitea.lan) :  
`openssl req -new -key gitea.lan.key -out gitea.lan.csr  -subj "/CN=gitea.lan"`

extension X509 V3 :
```txt
cat << EOF > gitea.lan.ext
authorityKeyIdentifier=keyid,issuer
basicConstraints=CA:FALSE
keyUsage = digitalSignature, nonRepudiation, keyEncipherment, dataEncipherment
subjectAltName = @alt_names

[alt_names]
DNS.1 = gitea.lan
EOF
```

le certificat final :  
`openssl x509 -req -in gitea.lan.csr -CA lan.pem -CAkey lan.key \
-CAcreateserial -out gitea.lan.crt -days 3650 -sha256 -extfile gitea.lan.ext`

enregistrement de la pair en secret dans kubernetes pour application au niveau de l'ingress  
`kubectl create secret tls gitea-secret \  
  --cert=./gitea.lan.crt \  
  --key=./gitea.lan.key`

secret pour import du pem dans les pod :  
`kubectl create secret generic lan-pem --from-file=lan.pem`

Le secret est ensuite désigné dans l'IngressRoute pour  assurer la terminaison TLS  
Besoin de créer et fournir manuellement des certificats pour Gitea et headlamp, la création et gestion des certificats est automatisé par la suite avec cert-manager installé par healmRealease (FluxCD)  
a noter que cert-manager ne marche que sur des Ingress et Gateway

## Gitea

`kubectl apply -f gitea.yaml`

intégrer openid pour SSO (une fois keycloak en place) :  
depuis l'interface web aller sur administration du site > identié et accès > source d'authentification  
créer une entrée Oauth2 avec un fournisseur OpenID connect  

côté keycloak mettre client authentification pour credential  

openid connect url de découverte :  
https://keycloak.lan/realms/lan/.well-known/openid-configuration 

## FluxCD

FluxCD permet de reconcilier l’état actuel avec celui attendu par le un dépôt git. Celà permet d’herbeger la configuration du cluster sous git et de pouvoir utiliser les pratiques DevOPS (version control, code review, and CI/CD pipelines, automatisations) ce qu’on appel le GitOps.

Pour le bootstrap vers Gitea on a besoin que gitea.lan soit connu de CoreDNS (ce qui pose problème en l'absence de server DNS).

on applique une ConfigMap pour le définir :

```yaml
kind: ConfigMap
apiVersion: v1
metadata:
  name: coredns-custom
  namespace: kube-system
data:
  gitea.server: |
    gitea.lan {
      hosts {
          192.168.1.200 gitea.lan
          fallthrough
      }
    }
```

On l’applique avec :  
`kubectl apply -f configmap`

puis :  
`flux bootstrap gitea --hostname=gitea.lan --owner=admin --repository=k3s --token-auth --private=false --personal=true --branch=main --ca-file=/mnt/raid/nas/ssl/lan.pem`

```nix
  environment.variables.KUBECONFIG = "/etc/rancher/k3s/k3s.yaml";
```

le boostrap vas échoué au moment des reconciliation mais il sera bien ajouté en tant que source  
la configmap est present dans le depots (dossier config)

## secrets - SOPS

https://kubernetes.io/docs/concepts/configuration/secret
la valeur doit toujours être encodé en base64

pour la gestion des secrets, permet le chiffrements de fichier et leur déchiffrements ici avec age

création de la pair de clef :  
`age-keygen -o keys.txt`

le fichier contient la clef public et privé  
la public chiffre et la privé déchiffre  
si pas spécifier dans la commande pour déchiffrement le programme la cherche dans `~/.config/sops/age/keys.txt`

enrollement dans le cluster :  
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: sops-age-key
  namespace: flux-system # Doesn't work with default namespace
data:
  identity.agekey: <clef privé keys.txt BASE64>
```

et kubectl apply  
ou directement  

```bash
cat keys.txt | kubectl create secret generic sops-age \
                                   --namespace=flux-system \
                                   --from-file=age.agekey=/dev/stdin
```

création d'un fichier de config SOPS .sops.yaml à la racine du dépôt pour la commande sops soit preconfigurer avec les bons champ :
```yaml
creation_rules:
  - encrypted_regex: '^(data|stringData)$'
    age: age1dyl0es8xaqda3qr0dmlrapdgz5ffslkv2sag5amccus8qdfgtsqslmk4hy
```

pour configurer le déchiffrement dans le cluster on peut éditer directement le kustomization sous gotk-sync.yaml avec :

```yaml
spec:
  ...
  decryption:
    provider: sops
    secretRef:
      name: sops-age
```

pour le chiffrement il suffit de faire : `sops encrypt -i nom-du-fichier.yaml`  
chiffre in-place (remplace le fichier visé par sa version chiffré)  
la clef publique pour le chiffrement est récupéré du fichier de config (le fichier doit être dans le chemin d'où la commande est lancé)

en cas de reinstallation il faut temporairement retirer le dossier secrets et et le ca-issuer du cluster pour que la reconciliation fonctionne.
la decryption est fonctionnelle ensuite.

## cert-manager

notre root CA est déclaré dans un secret (ca-key-pair.yaml), clef privé et publique en base64, respecter le formattage : https://kubernetes.io/docs/concepts/configuration/secret/#tls-secrets  
on le chiffre ensuite par SOPS et on le déclare ensuite en tant qu'issuer dans un autre secret (ca-issuer.yaml)  
On peut ensuite configurer les ingress pour générer automatiquement un certificat pour le service que l'on expose  

## renovate

(besoin du gitea runner, voir le README du dossier apps)  
rennovate :

suivre :
https://about.gitea.com/resources/tutorials/use-gitea-and-renovate-bot-to-automatically-monitor-software-packages

créer un compte pour le bot renovate + un token  
creér un renovate.json à la racine du dépôt sur lequel renovate doit agir + ajouter le compte du bot en collaborateur  
créer un dépôts pour la config de renovate  
mettre dans ce dépôt le config.json et le workflows de renovate  
mettre le token dans ce dépôt  

pb du runner :

git semble ignorer le system store alors que le pem est bien mapper  
=> ajout d'env var supplémentaire NODE_EXTRA_CA_CERTS et GIT_SSL_CAINFO pointant vers le pem, dans le workflow et le manifest

A aussi besoin d'un token GITHUB pour récupérer des changelogs :

ajout d'une env var RENOVATE_GITHUB_COM_TOKEN et ajouter le token dans le dépôt

renovate ne lit pas les manifest déclarant plusieurs éléments (séparé par trois -), il ne lit que le premier

## DNS

comme vue avec fluxcd, k3s par CoreDNS n'a pas connaissance des pod en dehors des fichier hostname  
les déploiements peuvent dialoguer entre eux (backend) au niveau du service (ex : "redis://redis:6379" renvoi vers le déploiement redis)  
si un pod à besoin d'en invoquer un autre mais depuis l'utilisateur (frontend) alors au il faut ajouter sont entrée en hostname dans le manifest  
exemple, ocis invoque keycloak pour l'authentification :  
    spec:
      hostAliases:
      - ip: "192.168.1.200"
        hostnames:
          - "owncloud.lan"
          - "keycloak.lan"

## serveur DNS

il faut ajouter un entrypoints a traefik avec une HelmChartConfig pour accepter les flux UDP (voir dossier config)  
on expose ensuite le pod a l'aide du CRD traefik IngressRouteUDP  
aussi possible avec l'UDProute de la Gateway API mais n'est pas supporte par traefik

## commandes utiles

debug les reconciliation :  
flux get ks

lancer une réconciliation :  
flux reconcile kustomization flux-system --with-source

pb de node unschedulable :  
kubectl patch nodes searxng.lan --patch '{"spec":{"unschedulable": false}}'

Voir les logs d'un pod :  
kubectl logs pod/pod-name

lancer des commandes dans un pod :  
kubectl exec -it pod/nom-du-pod -- (commandes)  
lancer /bin/bash (ou autre shell) permet du coup d'etre dans le shell du conteneur

suppression d'un namespace :  
kubernetes est a chier a ce sujet, les namespace reste bloque en terminating  
seule solution est de modifier manuellememnt la config pour y retirer les finalizers  
yaml ou json possible pour cela (json ne marchais pas d'experience)  
https://phoenixnap.com/kb/kubernetes-delete-namespace  

curl -k -H "Content-Type: application/json" -X PUT --data-binary @tmp.json http://127.0.0.1:8001/api/v1/namespaces/[your-namespace]/finalize  
ou  
curl -k -H "Content-Type: application/yaml" -X PUT --data-binary @tmp.yaml http://127.0.0.1:8001/api/v1/namespaces/[your-namespace]/finalize  
