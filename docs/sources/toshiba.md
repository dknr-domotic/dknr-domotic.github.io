# Toshiba

**dknr-toshiba** lit et pilote les climatiseurs **Toshiba** équipés d'un module wifi. Ces modules n'offrent aucun accès local : le projet passe par le cloud Toshiba, avec la même API que l'application Toshiba Home AC Control.

[Dépôt GitHub](https://github.com/dknr-domotic/dknr-toshiba){ .md-button }

![Tableau de bord dknr-toshiba](https://raw.githubusercontent.com/dknr-domotic/dknr-toshiba/master/sshot/dknr-toshiba_screenshot.png)

!!! warning "Une source qui dépend du cloud"
    Sans internet ou en cas de panne chez Toshiba, l'état des climatiseurs n'est plus lu et les commandes ne passent plus. L'API utilisée n'est pas publique : Toshiba peut la changer sans préavis. Ce projet n'est ni édité ni soutenu par Toshiba.


## Fonctionnalités

- **Connexion avec le compte Toshiba Home AC Control**.
- **Plusieurs climatiseurs** d'un même compte.
- **État reçu en direct** : un changement fait depuis la télécommande ou l'application est connu dès que Toshiba le transmet, sans interroger son cloud en boucle.
- **Pilotage** : marche / arrêt, mode, consigne, ventilation, direction, limitation de puissance, fonctions (Eco, puissance maximale, hors gel 8 °C...) et purificateur.
- **Seules les options disponibles** sur chaque climatiseur sont proposées.
- **Températures** intérieure et extérieure.
- **Consommation** des climatiseurs qui la mesurent, avec graphiques par heure et par jour.
- **Discovery Home Assistant** en lecture et pilotage.


## Matériel

- Un ou plusieurs climatiseurs Toshiba avec module wifi, intégré ou ajouté, déjà enregistrés dans l'application Toshiba Home AC Control.
- La machine Docker avec un accès à internet : elle doit joindre `mobileapi.toshibahomeaccontrols.com` (port 443) et `toshibasmaciothubprod.azure-devices.net` (port 8883).

Testé avec les modules wifi de type B (**RB-N105S-G**, **RB-N106S-G**). Les autres modules reconnus par l'application passent par le même cloud et devraient fonctionner.


## Connecter le compte

Page **Compte** : saisissez le **nom d'utilisateur** et le **mot de passe** du compte Toshiba Home AC Control. Le nom d'utilisateur est celui choisi à la création du compte dans l'application, ce n'est pas l'adresse e-mail.

!!! note "Le mot de passe est enregistré"
    Toshiba ne fournit pas de jeton de session renouvelable : le mot de passe est conservé dans le volume du conteneur, pour se reconnecter seul après un redémarrage ou quand Toshiba ferme la session. Si Toshiba refuse le mot de passe, il est effacé et le projet ne retente rien : il faut se reconnecter depuis cette page.

La ligne **Dernière erreur** donne la réponse exacte de Toshiba en cas d'échec. Le bouton **Déconnecter** efface le compte, son mot de passe, ses climatiseurs et leurs topics MQTT.

Chaque installation du projet se présente à Toshiba avec son propre identifiant : le compte peut rester utilisé en même temps par l'application ou par un autre système.


## Lecture et pilotage

Les changements d'état et les températures sont envoyés par Toshiba dès qu'ils se produisent. En complément, les climatiseurs et leur consommation sont relus toutes les 15 minutes. Toshiba bloque les accès trop fréquents : le projet suspend alors ses accès pendant le délai demandé, 15 minutes au plus.

Dans la page **Piloter**, le bouton coloré est la valeur actuelle : il change quand le climatiseur a confirmé la commande. Avec plusieurs climatiseurs, une liste permet de choisir celui à afficher.

- La **consigne** va de 17 à 30 °C, et de 5 à 13 °C avec la fonction hors gel 8 °C.
- Certaines **fonctions** n'existent que dans certains modes (le hors gel, le sommeil et le chauffage au sol en mode chaud, par exemple) : seules celles du mode en cours sont proposées.
- La **puissance** limite la puissance du climatiseur à 50, 75 ou 100 %.

Comme la source dépend du cloud, l'entité **`fault`** passe à `1` dès que le compte n'est plus connecté, que la liaison avec Toshiba est perdue ou que le climatiseur ne donne plus de nouvelles : servez-vous-en comme alerte.

Le tableau de bord du projet n'est pas protégé par mot de passe : ne l'exposez pas en dehors de votre réseau local.


## Consommation

La page **Surveiller** montre la consommation par heure (24 dernières heures) et par jour (14 derniers jours) des climatiseurs qui la mesurent. Toshiba donne un cumul, relevé toutes les 15 minutes : les graphiques se remplissent à partir de la connexion du compte.


## MQTT

L'identifiant d'un appareil est celui donné par Toshiba au climatiseur, affiché dans la page **Compte**.

| Topic | Contenu |
| --- | --- |
| `dknr/get/toshiba/<id>/<entité>` | Valeur, retenue. |
| `dknr/set/toshiba/<id>/<entité>` | Commande. Une commande retenue est ignorée. |
| `dknr/set/toshiba/<id>/refresh` | Lecture immédiate (une par 20 secondes au plus). |

| Entité | Valeur |
| --- | --- |
| `fault` | `1` en défaut : compte non connecté, liaison avec Toshiba perdue depuis 5 minutes, ou aucune nouvelle du climatiseur depuis 40 minutes. `0` sinon. |
| `state` | `1` en fonction, `0` à l'arrêt, en lecture et en commande. |
| `mode` | `auto`, `cool` froid, `heat` chaud, `dry` déshumidificateur, `fan` ventilation. |
| `temperatureSetpoint` | Consigne en °C, nombre entier. |
| `fanRate` | `auto`, `quiet` silence, `1` à `5`. |
| `fanDirection` | `off` fixe, `vertical`, `horizontal`, `both` toutes directions, `fixed1` à `fixed5` positions fixes. |
| `powerLimit` | `50`, `75` ou `100` (%). |
| `preset` | Fonction en cours : `off` aucune, `high_power`, `eco`, `silent1`, `silent2`, `heating8` hors gel 8 °C, `sleep`, `floor`, `comfort`. |
| `purifier` | `1` en fonction, `0` à l'arrêt. |
| `temperatureIndoor` | Température intérieure en °C. |
| `temperatureOutdoor` | Température extérieure en °C. |
| `energy` | Consommation cumulée, en Wh. |

Seules les entités et les options disponibles sur le climatiseur sont déclarées. Les commandes de liste acceptent la clé ou le nom de l'option.


## Avec DKNR Domotic

Les entités d'un climatiseur se rangent dans une pièce comme celles des autres sources. L'interrupteur marche / arrêt et la consigne peuvent être pilotés par une scène, à la place d'un radiateur par exemple.
