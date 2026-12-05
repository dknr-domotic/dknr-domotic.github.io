# Teleinfo

**dknr-teleinfo** lit la **téléinformation client** (TIC) d'un compteur électrique comme le Linky, décode ses trames et publie les index, la puissance et l'intensité sur MQTT. Il garde aussi son propre historique de consommation.

[Dépôt GitHub](https://github.com/dknr-domotic/dknr-teleinfo){ .md-button }

![Tableau de bord dknr-teleinfo](https://raw.githubusercontent.com/dknr-domotic/dknr-teleinfo/master/sshot/dknr-teleinfo_screenshot.png)


## Fonctionnalités

- **Lecture et décodage des trames TIC** : index par période tarifaire, puissance, intensité.
- **Historique de consommation** dans InfluxDB : par heure (24 dernières heures), par jour (7 derniers jours), par mois (12 derniers mois) et par an, détaillé par période tarifaire.
- **Discovery Home Assistant**.

Dans DKNR Domotic, ces entités alimentent la page **Énergie** (puissance du réseau, compteurs, tarif en cours) et la routine *tarif* des scènes.


## Matériel

- Un compteur avec sortie TIC (Linky, ou compteur électronique plus ancien).
- Une interface entre le compteur et la machine, par exemple une **clé USB TIC**.
- Les droits d'accès au port USB correspondant dans le conteneur.


## Installation

Le `docker-compose.yaml` du dépôt lance **dknr-teleinfo** et une base **InfluxDB 2** (`dknr_teleinfo_influxdb`) qui conserve une mesure par minute et par compteur, sans limite de durée. Donnez au conteneur l'accès au port de la clé TIC (`/dev/ttyUSB0` par exemple), puis ajoutez le compteur depuis la page **Ajouter un compteur** : un nom, un emplacement et le connecteur (port série) utilisé.

Aucune variable supplémentaire n'est obligatoire. Pour utiliser une autre base InfluxDB 2 :

| Variable | Par défaut |
| --- | --- |
| `DKNR_INFLUX_TOKEN` | `dknr-teleinfo-influxdb-token` |
| `DKNR_INFLUX_URL` | `http://dknr_teleinfo_influxdb:8086` |
| `DKNR_INFLUX_ORG` | `dknr` |
| `DKNR_INFLUX_BUCKET` | `teleinfo` |

!!! warning "InfluxDB"
    - Au premier démarrage, InfluxDB est créé avec `DKNR_USERNAME` et `DKNR_PASSWORD`, qui doit faire **8 caractères minimum**.
    - Le jeton par défaut convient tant que le port 8086 n'est pas exposé. Sinon, définissez le vôtre (`openssl rand -hex 32`).
    - Jeton, organisation et bucket ne sont appliqués qu'à la première initialisation.


## Surveillance de la lecture

Après une microcoupure ou un incident sur la machine hôte (une VM Proxmox dont le port USB est partagé, par exemple), la lecture peut rester bloquée ou ne donner que des trames illisibles. dknr-teleinfo surveille donc chaque port série :

- le port passe **en défaut** après 5 trames mal décodées de suite, ou 60 secondes sans trame valide sur un port qui a déjà fonctionné ;
- en défaut, le port est **fermé puis rouvert**, de nouveau après 1, 2, 4 et 8 minutes, puis toutes les 10 minutes ;
- à partir de la troisième tentative, la **clé USB est aussi réinitialisée**, comme si elle était débranchée puis rebranchée, si le conteneur y a accès ;
- le défaut est levé après 3 trames valides de suite.

L'état est publié dans l'entité `FAULT` (`1` en défaut, `0` sinon), déclarée comme alerte.

Pour autoriser la réinitialisation de la clé, partagez le bus USB avec le conteneur en décommentant ces lignes du `docker-compose.yaml` :

```yaml
    device_cgroup_rules:
      - 'c 189:* rwm'
    volumes:
      - /dev/bus/usb:/dev/bus/usb
```

Le petit programme `dknr-usbreset` de l'image ne peut réinitialiser que la clé d'un port série que Node-RED a déjà le droit d'ouvrir. Sans ces lignes, la réinitialisation échoue simplement (le résultat apparaît dans le journal de Node-RED). Dans une VM Proxmox, elle est transmise à la clé partagée avec la VM.

!!! tip "Si le défaut persiste"
    La clé n'est probablement plus visible sous le même nom (revenue en `/dev/ttyUSB1`, par exemple) : redémarrez le conteneur, ou débranchez et rebranchez la clé. Pour limiter ce cas, partagez la clé avec la VM Proxmox **par son identifiant (vendor/product)** plutôt que par son port USB, et indiquez dans le `docker-compose.yaml` le chemin stable `/dev/serial/by-id/...` de la clé.


## MQTT

Les valeurs sont publiées sur `dknr/get/teleinfo/<compteur>/<entité>`, avec leur discovery sur `dknr/discovery/teleinfo/...`. La source est en lecture seule.
