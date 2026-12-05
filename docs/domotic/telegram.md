# Telegram

DKNR Domotic peut répondre à vos questions sur la maison depuis Telegram, et y envoyer des alertes et un résumé journalier. Le bot ne fait que des appels sortants vers Telegram : rien à ouvrir depuis internet.


## Mise en place

1. Créez un bot avec [@BotFather](https://t.me/BotFather) et mettez son jeton dans la variable `DKNR_TELEGRAM_TOKEN` du conteneur DKNR Domotic. Sans elle, Telegram est entièrement désactivé.
2. Écrivez au bot depuis Telegram : s'il ne vous connaît pas, il répond avec votre numéro de chat.
3. Mettez ce numéro dans `DKNR_TELEGRAM_ID` pour le compte `admin` (puis redémarrez le conteneur), ou dans le champ **Telegram** d'un utilisateur, page **Configuration**.

| Variable | Rôle |
| --- | --- |
| `DKNR_TELEGRAM_TOKEN` | Jeton du bot. |
| `DKNR_TELEGRAM_ID` | Numéro de chat du compte `admin`. |
| `DKNR_TELEGRAM_SUMMARY` | Heure du résumé journalier, `20:00` par défaut, `off` pour ne pas l'envoyer. |

!!! warning "Un bot par conteneur"
    Un même jeton ne doit servir qu'à un seul conteneur : un second DKNR Domotic (de test par exemple) a besoin de son propre bot.


## Ce que reçoit un compte lié

Un compte lié reçoit tout : les alertes et le résumé journalier. Ses questions suivent les droits de son [niveau](utilisateurs.md), comme le tableau de bord.

- **Questions** : `/maison`, `/pieces`, `/piece nom`, `/cherche texte`, `/problemes`, `/scenes`, `/resume` (en anglais : `/house`, `/rooms`, `/room`, `/search`, `/problems`, `/scenes`, `/summary`). Un nom de pièce ou un texte sans commande marche aussi.
- **Alertes** : entités muettes, piles faibles, alertes actives (dont les défauts des sources), scènes en erreur. Un message quand un problème apparaît, un autre quand il est résolu.
- **Résumé journalier** : températures du jour des sondes extérieures choisies dans la page **Énergie**, prévision du lendemain, énergie du jour et ce qui reste à vérifier.
