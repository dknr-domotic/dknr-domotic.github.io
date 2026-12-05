# État de la maison

La page **Configuration** (administrateur) montre ce qui est à vérifier, le résumé du jour et l'état des services : MQTT, sources, Home Assistant, Telegram, MCP.

Ce qui est à vérifier :

- les sources qui redémarrent en boucle ou restent bloquées au démarrage ;
- les alertes actives, dont les entités `fault` des sources ;
- les piles faibles ;
- les entités muettes ;
- les anomalies des scènes.

C'est la même liste que dans le [résumé Telegram](telegram.md).


## Dépôt d'état

DKNR Domotic peut envoyer lui-même cette liste, toutes les 30 minutes, à un service extérieur qui garde le dernier état, par exemple pour un résumé du matin. C'est la maison qui appelle : aucun port à ouvrir, rien n'entre.

Mettez l'adresse complète (https) dans `DKNR_STATUS_URL` et le jeton dans `DKNR_STATUS_TOKEN`, puis redémarrez le conteneur. Sans ces deux variables, rien n'est envoyé.

L'envoi est un `POST` JSON avec l'en-tête `Authorization: Bearer <jeton>`, qui contient `source`, `version`, `generated_at`, `alerts`, `low_batteries`, `silent` et `scene_anomalies`, et pour chaque entité : nom, pièce, élément, valeur, unité et dernière nouvelle. L'état du nœud `status` (onglet **status** de l'éditeur) montre l'heure du dernier envoi réussi.
