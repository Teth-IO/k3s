# K3S

<p>IaC (Infrastructure as Code)<br>
GitOps avec fluxcd<br>
Stockage en local path vers un pool ZFS chiffré<br>
Gestion des secrets avec SOPS<br>
propre CA et zone DNS<br>
Supervision par headlamp<br>
MAJ auto des déploiement par renovate</p>

## Stockage

<p>on est ici sous un cluster d'un noeud donc pas de volume distribués<br>
par défaut kubernetes marche avec des volumes<br>
ici par simplicité on preferera des volumes en localPath qui pointe vers le raid<br>
les helm vont créer des pvc qui avec local-path-provisioner de k3s irront par défaut sous /var/lib/rancher/k3s/storage<br>
on peut modifier le chemin dans la ConfigMap local-path-config</p>

## Certificat Authority

créer la key :  
`openssl genrsa -out lan.key 4096`  
creér le root certificate (le common name indique le domaine sous lequel on signe, ici lan)   
le root certificate (lan.pem) est à installer sur toutes les machines qui ont besoin d'accéder aux services lan  
`openssl req -x509 -new -nodes -key lan.key -sha256 -days 3650 -out lan.pem -subj "/CN=lan"`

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

Le secret est ensuite désigné dans l'IngressRoute pour  assurer la terminaison TLS  
Besoin de créer et fournir manuellement des certificats pour Gitea et headlamp, la création et gestion des certificats est automatisé par la suite avec  cert-manager installé par healmRealease (FluxCD)  
a noter que cert-manager ne marche que sur des Ingress et Gateway

## Gitea

`kubectl apply -f gitea.yaml`

intégrer openid pour SSO (une fois keycloak en place) :  
depuis l'interface web aller sur administration du site > identié et accès > source d'authentification  
créer une entrée Oauth2 avec un fournisseur OpenID connect  

côté keycloak mettre client authentification pour credential  

création d'un secret avec le pem :  
kubectl create secret generic lan-pem --from-file=lan.pem  
=> le mapper dans le conteneur en lecture seule  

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
`flux bootstrap gitea --hostname=gitea.lan --owner=admin --repository=test --token-auth --private=false --personal=true --branch=main --ca-file=/root/workdir/lan.pem`

```nix
  environment.variables.KUBECONFIG = "/etc/rancher/k3s/k3s.yaml";
```

## SOPS

pour la gestion des secrets, permet le chiffrements de fichier et leur déchiffrements ici avec age

création de la pair de clef :  
`age-keygen -o keys.txt`

le fichier contient la clef public et privé  
la public chiffre et la privé déchiffre  
si pas spécifier dans la commande pour déchiffrement le programme la cherche dans `~/.config/sops/age/keys.txt`

enrollement dans le cluster :  
```txt
cat keys.txt |
kubectl create secret generic sops-age \
--namespace=flux-system \
--from-file=keys.txt=/dev/stdin
```

création d'un fichier de config SOPS .sops.yaml à la racine du dépôt pour la commande sops soit preconfigurer avec les bons champ :
```txt
creation_rules:
  - encrypted_regex: '^(data|stringData)$'
    age: age1dyl0es8xaqda3qr0dmlrapdgz5ffslkv2sag5amccus8qdfgtsqslmk4hy
```

pour pour configurer le déchiffrement dans le cluster on peut éditer directement le kustomization sous gotk-sync.yaml avec decryption.provider sops et decryption.secretRef.name sops-age

pour le chiffrement il suffit de faire : `sops encrypt -i *.yaml`  
chiffre in-place (remplace le fichier visé par sa version chiffré)  
la clef publique pour le chiffrement est récupéré du fichier de config (le fichier doit être dans le chemin d'où la commande est lancé)

## cert-manager

notre root CA est déclaré dans un secret et est utilisé en tant qu'issuer  
génère automatiquement un certificat avec l'ingress du service que l'on expose

## Headlamp

Créer le compte de service :  
https://headlamp.dev/docs/latest/installation/#create-a-service-account-token

## renovate

setup les gitea actions :  
gitea runner :

<p>créer un runner dépuis l'interface web, récupérer le token pour le manifest du runner<br>
besoin de l'image Docker in Docker (dind) comme on est sur kubernetes<br>
utilisation de l'image de vegardit https://github.com/vegardit/docker-gitea-act-runner sinon pb de timeout réseau ce qui fait échoué les actions<br>
nécessite securityContext: privileged: true<br>
comme ici le CA et les nom de domaine ne sont pas resolvable sans configuration on tout nouveau monde de douleur s'ouvre à nous pour que les conteneurs dans le pod puisse se connecter :</p>
	-> besoin que le reseau docker soit sur host sinon pas de résolution dns possible GITEA_RUNNER_JOB_CONTAINER_NETWORK
	-> besoin de bind mount le pem venant du volume mount du pod pour fournir le certificat

=> vérifier que le runner apparait bien dans l'interface web

rennovate :

suivre :
https://about.gitea.com/resources/tutorials/use-gitea-and-renovate-bot-to-automatically-monitor-software-packages

<p>créer un compte pour le bot renovate + un token<br>
creér un renovate.json à la racine du dépôt sur lequel renovate doit agir + ajouter le comppte du bot en collaborateur<br>
créer un dépôts pour la config de renovate<br>
mettre dans ce dépôt le config.json et le workflows de renovate<br>
mettre le token dans ce dépôt</p>

pb du runner :

git semble ignorer le system store alors que le pem est bien mapper  
=> ajout d'env var supplémentaire NODE_EXTRA_CA_CERTS et GIT_SSL_CAINFO pointant vers le pem, dans le workflow et le manifest

A aussi besoin d'un token GITHUB pour récupérer des changelogs :

ajout d'une env var RENOVATE_GITHUB_COM_TOKEN et ajouter le token dans le dépôt

renovate ne lit pas les manifest déclarant plusieurs éléments (séparé par trois -), il ne lit que le premier

## DNS

<p>comme vue avec fluxcd le server n'a pas connaissance des déploiements en dehors du fichier hostname<br>
les déploiements peuvent dialoguer entre eux (backend) au niveau du service (ex : "redis://redis:6379" renvoi vers le déploiement redis)<br>
si un déploiement à besoin d'en invoqué un autre mais depuis l'utilisateur (frontend) alors au il faut ajouter sont entré en hostname dans le déploiement<br>
exemple, ocis invoque keycloak pour l'authentification :</p>
    spec:
      hostAliases:
      - ip: "192.168.1.200"
        hostnames:
          - "owncloud.lan"
          - "keycloak.lan"

## commandes utiles

debug les reconciliation :  
flux get ks

flux reconcile kustomization flux-system --with-source

=> pb de node unschedulable  
kubectl patch nodes searxng.lan --patch '{"spec":{"unschedulable": false}}'
