# <span style="color: #60A5FA;">📡 Appeler l'API</span>

Envoie le jeton d'accès dans l'en-tête de chaque appel :

```
Authorization: Bearer ACCESS_TOKEN
```

## <span style="color: #60A5FA;">🔷 Adresses</span>

| Adresse | Accès demandé | Donne |
| --- | --- | --- |
| `GET /portal/api/v1/moi` | `profil` | Le profil de l'utilisateur |
| `GET /portal/api/v1/avatar` | `profil` | Son avatar (image) |
| `GET /portal/api/v1/amis` | `amis.lire` | Ses amis |
| `GET /portal/api/v1/temps-de-jeu` | `temps_de_jeu.lire` | Son temps de jeu |

Elles commencent toutes par `https://nookup.me`.

## <span style="color: #60A5FA;">🔷 Profil</span>

`/moi` renvoie `id`, `nom`, `pseudo` et `avatar`. L'adresse e-mail n'est jamais donnée.

## <span style="color: #60A5FA;">🔷 Amis</span>

`/amis` ne liste que les amis qui ont eux aussi autorisé ton application.

## <span style="color: #60A5FA;">🔷 Temps de jeu</span>

`/temps-de-jeu` renvoie le temps de jeu PlatoGames de l'utilisateur, tel que Nookup l'a lu en dernier :

- `total_secondes` : le total ;
- pour chaque jeu, `secondes`, `premiere_partie` et `derniere_partie` ;
- `maj` : la date de cette lecture, en millisecondes.

> Si l'utilisateur n'a pas lié son compte PlatoNetwork à Nookup, la réponse est une erreur 404 avec `"code": "compte_non_lie"`.

---

**🚀 N'hésitez pas à nous donner votre avis sur cet article.**
