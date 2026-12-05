# Assistant (MCP)

DKNR Domotic expose un serveur [MCP](https://modelcontextprotocol.io) **en lecture seule** sur `http://<ip du serveur>:1880/mcp`, pour qu'un assistant comme Claude lise l'installation : pièces, entités, historique, scènes et le détail de leur dernier échec, entités muettes et alertes. Il ne pilote rien.


## Mise en place

1. Connectez-vous au tableau de bord (niveau parent ou administrateur), page **Authentification**, et cliquez sur **Nouvelle clé MCP**. Copiez la clé : elle n'est affichée qu'une fois. **Retirer la clé** la désactive aussitôt.
2. Déclarez le serveur dans votre client MCP, avec la clé dans l'en-tête `x-api-key` (ou `Authorization: Bearer <clé>`). Par exemple avec Claude Code :

```bash
claude mcp add --transport http dknr http://<ip>:1880/mcp --header "x-api-key: <clé>"
```

La clé donne les droits de son utilisateur, ni plus ni moins.

!!! warning "Réseau local"
    Le serveur est fait pour le réseau local : ne l'ouvrez pas vers internet sans proxy HTTPS.
