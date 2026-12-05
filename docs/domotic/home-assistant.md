# Home Assistant

Les sources DKNR déclarent elles-mêmes leurs entités à Home Assistant par la discovery MQTT : elles s'utilisent avec Home Assistant même sans DKNR Domotic. DKNR Domotic ne publie rien de plus pour ces entités, il n'y a donc pas de doublon : il **range** dans Home Assistant les entités déjà déclarées, comme dans son tableau de bord, par l'API WebSocket de Home Assistant.


## Ce qui est recopié

- **Zone** : la pièce de l'entité. Les zones manquantes sont créées.
- **Nom** : le nom donné dans DKNR Domotic.
- **Masquage** : une entité cachée ou bloquée dans DKNR Domotic est masquée dans Home Assistant (ni désactivée, ni supprimée).
- **Étiquette** : une étiquette par élément (Lumière, Volet, Température...), dans la langue du compte `admin`. Les autres étiquettes de l'entité sont conservées.

La recopie a lieu une minute après le démarrage, puis toutes les 5 minutes, et n'envoie que les différences. Elle ne touche qu'aux entités dont l'identifiant unique commence par `dknr_`, celles des sources DKNR. Les scènes restent dans DKNR Domotic.

Quand une source a changé le type d'une entité, Home Assistant garde l'ancienne entité, indisponible, à côté de la nouvelle : DKNR Domotic ne recopie que celle qui fonctionne et masque les autres. Vous pouvez supprimer ces anciennes entités dans Home Assistant.


## Mise en place

1. Dans Home Assistant, page de votre profil, onglet **Sécurité**, créez un **jeton d'accès longue durée**.
2. Mettez l'adresse de Home Assistant dans `DKNR_HA_URL` (par exemple `http://192.168.1.10:8123`) et le jeton dans `DKNR_HA_TOKEN`, puis redémarrez le conteneur. Sans ces deux variables, la recopie est désactivée.


## Les modes de la maison

Les [modes et capteurs de la maison](modes.md) (source interne `dknr`) sont aussi déclarés à Home Assistant, sur l'appareil **DKNR Domotic**, si le champ **Topic découverte Home Assistant** de la configuration MQTT est rempli (`homeassistant` en général). Les modes et les limites horaires s'y pilotent, avec les libellés dans la langue du compte `admin`.
