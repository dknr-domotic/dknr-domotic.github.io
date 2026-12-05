# UniFi

**dknr-unifi** lit l'état d'un réseau **UniFi** : une console UniFi OS (UDM-Pro, UDM SE, UCG...) avec UniFi Network et UniFi Protect, et en option un NAS UniFi (UniFi Drive). Tout se fait en local, sans le cloud Ubiquiti.

[Dépôt GitHub](https://github.com/dknr-domotic/dknr-unifi){ .md-button }

!!! warning "Une API interne"
    Le projet utilise l'API interne des consoles, celle de leur interface web : elle n'est pas publique et peut changer à chaque mise à jour. Si une réponse ne ressemble plus à ce qui est attendu, l'entité `fault` de la console passe à `1` au lieu de publier des valeurs fausses. Ce projet n'est ni édité ni soutenu par Ubiquiti.


## Fonctionnalités

- **Lecture seule**, avec un compte local dédié sur chaque console.
- **Internet** : état de la connexion et latence vus par la passerelle.
- **Appareils réseau** : passerelle, switchs et bornes Wi-Fi connectés, mise à jour disponible, température.
- **Présence des téléphones** sur le Wi-Fi, avec un délai de départ réglable et une réaction immédiate grâce aux événements de la console.
- **Caméras UniFi Protect** en temps réel : connexion, mouvement, détections intelligentes (personne, véhicule, animal) quand la caméra les fournit.
- **NAS UniFi Drive** : température, mise à jour disponible, occupation, état des espaces de stockage et des disques.
- **Défaut par console** (réseau, Protect, NAS).
- **Discovery Home Assistant**.


## Matériel

- Une console UniFi OS avec UniFi Network et/ou UniFi Protect, sur le réseau local de la machine Docker.
- En option, un NAS UniFi (UNAS) avec UniFi Drive.


## Installation

### Comptes UniFi

Créez sur chaque console un compte réservé au projet, avec **Restreindre à l'accès local** coché et un mot de passe long et aléatoire :

- **console UniFi OS** : UniFi Network et UniFi Protect en *Lecture seule* (View Only) ;
- **NAS** : UniFi Drive n'a pas de niveau en lecture seule, donnez le rôle le plus faible qui permet de voir le stockage. Le projet ne fait que des lectures.

N'utilisez pas le compte d'un autre outil : chacun garde le sien, que vous pouvez désactiver sans toucher aux autres.

### Variables

En plus des [variables communes](../demarrer/installation.md#les-variables-communes) :

| Variable | Rôle |
| --- | --- |
| `DKNR_UNIFI_HOST` | Adresse IP de la console UniFi OS (`ip` ou `ip:port`). |
| `DKNR_UNIFI_USERNAME`, `DKNR_UNIFI_PASSWORD` | Compte local de la console. |
| `DKNR_UNIFI_FINGERPRINT` | Empreinte SHA-256 du certificat de la console (avec ou sans `:`). |
| `DKNR_UNIFI_SITE` | Site UniFi Network, `default` si absent. |
| `DKNR_NAS_HOST`, `DKNR_NAS_USERNAME`, `DKNR_NAS_PASSWORD`, `DKNR_NAS_FINGERPRINT` | La même chose pour le NAS. Sans `DKNR_NAS_HOST`, le NAS n'est pas lu. |

Les mots de passe ne sont lus que dans ces variables : ils ne sont jamais enregistrés ni affichés.

### Empreinte des certificats

Les consoles UniFi ont un certificat auto-signé. Le projet l'**épingle** : il vérifie son empreinte avant d'envoyer quoi que ce soit, et ne parle pas à une console qui présente un autre certificat. Pour obtenir l'empreinte :

```bash
openssl s_client -connect <ip de la console>:443 </dev/null 2>/dev/null | openssl x509 -noout -fingerprint -sha256
```

Sans empreinte, ou avec une autre, la page **Etat** affiche le certificat vu, à vérifier puis à recopier dans la variable. Une mise à jour de la console peut changer son certificat : la page **Etat** le signale de la même façon.

### Sécurité de la connexion

- L'échange de clés **hybride post-quantique X25519MLKEM768** est proposé en premier. Une connexion de test, qui n'autorise que ce groupe et n'envoie rien, vérifie que chaque console l'accepte au démarrage, à chaque changement de certificat et une fois par jour : la page **Etat** affiche « confirmé » ou « refusé par la console ».
- Une connexion refusée met en pause les suivantes (1 minute, doublée à chaque refus jusqu'à 15 minutes), pour ne pas faire bloquer le compte.


## Présence des téléphones

Dans la page **Présence**, choisissez un appareil parmi ceux connectés, donnez-lui un nom, puis cliquez sur **Suivre**. Il devient une entité `presence`, à `1` tant qu'il est actif sur le réseau et pendant le **délai de départ** qui suit sa dernière activité (600 secondes par défaut, 60 au minimum, page **Configurer**) : un téléphone en veille coupe souvent son Wi-Fi quelques minutes.

La présence suit la dernière activité réelle du téléphone, pas la liste des clients de la console, où un téléphone parti reste quelques minutes. Une connexion ou une déconnexion déclenche une lecture immédiate : le retour est connu en quelques secondes.

!!! tip "Adresse MAC fixe"
    Un téléphone suivi doit garder la même adresse MAC : sur iPhone, réglez **Adresse Wi-Fi privée** sur *Fixe* (et non *Rotative*) pour votre réseau ; sur Android, gardez une adresse aléatoire par réseau, pas changeante.

**Ne plus suivre** efface aussi les topics MQTT et l'entité Home Assistant du téléphone.


## Lecture

- **Réseau** : toutes les 30 secondes par défaut (10 au minimum, réglable dans **Configurer**).
- **Protect** : en temps réel, l'état complet étant relu toutes les 5 minutes.
- **NAS** : toutes les 300 secondes par défaut (60 au minimum).

La page **Etat** montre pour chaque console la connexion, le certificat vu, l'échange de clés et la dernière lecture, puis chaque appareil lu avec ses valeurs et son identifiant MQTT.


## MQTT

| Topic | Contenu |
| --- | --- |
| `dknr/get/unifi/<id>/<entité>` | Valeur, retenue. |
| `dknr/set/unifi/<id>/refresh` | Lecture immédiate du réseau et du NAS (une par 20 secondes au plus). Une commande retenue est ignorée. |

| Identifiant | Appareil | Entités |
| --- | --- | --- |
| `network` | UniFi Network de la console | `fault`, `internet`, `latency` (ms), `clients` |
| `<mac>` | passerelle, switch, borne Wi-Fi | `connected`, `update`, `temperature` (°C, si l'appareil la donne) |
| `phone_<mac>` | téléphone suivi | `presence` |
| `protect` | UniFi Protect de la console | `fault`, `disk` (alerte disque), `usage` (% du stockage vidéo) |
| `cam_<mac>` | caméra | `connected`, `motion`, `person`, `vehicle`, `animal` |
| `nas` | NAS UniFi Drive | `fault`, `temperature`, `update`, `usage` (%) |
| `pool<n>` | espace de stockage du NAS | `problem`, `usage` (%) |
| `disk<baie>` | disque du NAS | `problem`, `temperature` (°C) |

Les binaires valent `1` pour vrai : défaut, connecté, mise à jour disponible, alerte, détection, présence. Les températures sont arrondies au degré.

| Entité | Valeur |
| --- | --- |
| `fault` | `1` quand la console n'est pas configurée, que son certificat ne correspond pas à l'empreinte, que la connexion est refusée ou qu'aucune lecture valide n'a abouti depuis 3 intervalles (2 minutes au minimum pour le réseau, 15 minutes pour le NAS). Pour Protect, aussi quand le temps réel est coupé depuis plus de 2 minutes. |
| `person`, `vehicle`, `animal` | Publiées seulement pour les caméras qui fournissent ces détections. Les caméras tierces (ONVIF) ajoutées à Protect ne donnent que le mouvement. |
| `problem` (stockage) | `1` quand l'espace n'est pas pleinement opérationnel ou protège moins de disques que prévu (reconstruction, disque manquant). |
| `problem` (disque) | `1` quand UniFi Drive ne voit pas le disque optimal ou signale un risque. |
| `update` (NAS) | Mise à jour disponible d'UniFi OS ou d'UniFi Drive. |

Seules les entités réellement fournies par les consoles sont publiées.
