# MaxiFollowers MCP

MaxiFollowers propose aux créateurs et aux petites entreprises des abonnés, des likes et des vues pour leurs réseaux sociaux, ainsi que des outils gratuits.

## Consulter le catalogue dans Codex

Le serveur public `https://www.maxifollowers.fr/mcp` utilise le transport Streamable HTTP. Les outils `list_services` et `get_service` permettent de lire les offres et les prix en cours sans clé.

Depuis un dossier quelconque, démarre une session Codex indépendante avec les deux outils de lecture.

```bash
codex exec --ignore-user-config --ephemeral --skip-git-repo-check --sandbox read-only \
  -c 'mcp_servers.maxifollowers.url="https://www.maxifollowers.fr/mcp"' \
  -c 'mcp_servers.maxifollowers.enabled_tools=["list_services","get_service"]' \
  'Consulte get_service pour TikTok, followers, locale fr et indique le prix du plus petit palier et son URL.'
```

La réponse fournit un prix et une URL de référence. Consulte la fiche officielle pour confirmer le tarif affiché au moment de ta recherche.

## Références publiques

- [Présentation de MaxiFollowers](https://www.maxifollowers.fr/a-propos/)
- [Carte de découverte et documentation du serveur](https://www.maxifollowers.fr/llms.txt)
- [Carte du serveur MCP au format JSON](https://www.maxifollowers.fr/.well-known/mcp/server-card.json)
- [Fiche publique des prix et des limites](https://www.maxifollowers.fr/llms-full.txt)
- [Répertoire des pages au format Markdown](https://www.maxifollowers.fr/markdown/index.md)
