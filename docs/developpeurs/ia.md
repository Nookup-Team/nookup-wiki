# <span style="color: #60A5FA;">🧠 Connecter une IA (MCP)</span>

Le portail propose un serveur MCP. Une IA compatible (Claude Code, Cursor, VS Code, Claude Desktop…) peut alors lister, créer et modifier tes applications, gérer tes équipes, sans que tu ouvres le portail. Tu gardes la main : chaque jeton a ses propres permissions, que tu peux changer ou retirer quand tu veux.

Adresse : `https://nookup.me/portal/mcp` (transport HTTP, authentification par jeton `Authorization: Bearer …`).

## <span style="color: #60A5FA;">🔷 Ajouter le jeton à ton IA</span>

1. Dans [Accès IA](https://nookup.me/portal/ia), clique sur « Nouveau jeton », donne-lui un nom, coche ce que l'IA a le droit de faire et choisis une durée. Copie le jeton affiché : il ne le sera plus.
2. Ajoute-le à ton IA avec l'un des exemples ci-dessous, en remplaçant `TON_JETON`.
3. Demande par exemple « liste mes applications Nookup », ou « change la description de mon application Mon jeu ». L'IA appelle les outils toute seule.

### <span style="color: #60A5FA;">🔶 Claude Code</span>

Une seule commande :

```
claude mcp add --transport http nookup https://nookup.me/portal/mcp --header "Authorization: Bearer TON_JETON"
```

### <span style="color: #60A5FA;">🔶 Cursor, VS Code et autres clients</span>

Pour ceux qui lisent un fichier de configuration MCP (`mcp.json` ou équivalent) :

```json
{
  "mcpServers": {
    "nookup": {
      "type": "http",
      "url": "https://nookup.me/portal/mcp",
      "headers": { "Authorization": "Bearer TON_JETON" }
    }
  }
}
```

### <span style="color: #60A5FA;">🔶 Clients qui ne lancent qu'un programme local</span>

C'est le cas de certaines versions de Claude Desktop. Passe par le pont `mcp-remote` :

```json
{
  "mcpServers": {
    "nookup": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://nookup.me/portal/mcp", "--header", "Authorization:Bearer TON_JETON"]
    }
  }
}
```

Chaque client a sa propre façon de nommer ces réglages. Si le tien ne ressemble pas à ces exemples, cherche dans son aide comment ajouter un serveur MCP « HTTP » avec un en-tête personnalisé.

> Les connecteurs qui n'acceptent qu'une connexion OAuth sans en-tête ne marchent pas encore.

## <span style="color: #60A5FA;">🔷 Ce que l'IA peut faire</span>

L'IA ne voit que les outils que son jeton autorise. Ceux de la documentation sont ouverts à tous les jetons.

| Permission | Outils |
| --- | --- |
| Aucune | `chercher_documentation`, `lire_documentation` |
| `apps.lire` | `moi`, `lister_applications`, `lire_application`, `lister_testeurs`, `lister_equipes`, `lire_equipe` |
| `apps.ecrire` | `creer_application`, `modifier_application` (nom, description, tags, site, conditions, confidentialité, adresses de retour, accès demandés) |
| `testeurs.gerer` | `ajouter_testeur`, `retirer_testeur` |
| `equipes.gerer` | `creer_equipe`, `rechercher_amis`, `inviter_dans_equipe` |

Exemples de demandes :

- « lis la documentation des bots et écris-moi un bot qui répond à !ping » ;
- « crée une application Mon jeu avec l'adresse de retour https://monsite.fr/retour » ;
- « crée une équipe Studio et invites-y mes amis qui s'appellent Léa ».

## <span style="color: #60A5FA;">🔷 Sécurité et limites</span>

- L'IA n'a jamais plus de droits que toi. Dans une équipe où tu es « Voir uniquement », elle ne pourra rien modifier, même avec toutes les permissions.
- Elle lit seulement les pages publiques de la documentation.
- Elle ne peut ni créer un bot, ni voir son jeton : tu le fais dans le portail.
- Elle ne peut jamais supprimer une application ou une équipe, lire ou réinitialiser un secret, gérer les webhooks, changer les rôles, retirer un membre ni transférer une équipe.
- À la création d'une application, le secret n'est pas renvoyé : génère-le toi-même dans OAuth2.
- Le jeton est un mot de passe. Ne le mets pas dans un dépôt ou un message. S'il fuit, retire-le dans Accès IA : l'accès est coupé tout de suite.
- 10 jetons par compte, 60 appels par minute et par jeton, durée de 7 jours à 1 an. Un jeton expiré s'arrête seul.
- Accès IA indique la dernière utilisation, le nombre d'appels et les dernières actions de chaque jeton.

---

**🚀 N'hésitez pas à nous donner votre avis sur cet article.**
