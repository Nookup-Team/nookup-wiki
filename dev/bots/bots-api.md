# <span style="color: #60A5FA;">📚 L'API des bots</span>

Les modules [Rust](bots-module.md), [Python](bots-python.md) et [Node.js](bots-node.md) utilisent cette API pour toi. Cette page sert à comprendre ce qu'ils font ou à appeler l'API directement.

## <span style="color: #60A5FA;">🔷 Requêtes</span>

Toutes les adresses commencent par `https://nookup.me/api/bot/v1`. Chaque requête porte le jeton du bot :

```
curl https://nookup.me/api/bot/v1/me -H "Authorization: Bot nkb_ton_jeton"
```

- Les corps et les réponses sont en JSON, sauf l'envoi de fichiers.
- Les dates sont en millisecondes depuis 1970.
- Les identifiants sont des textes, même quand ils ne contiennent que des chiffres.
- Une action sans résultat répond `204`, sans corps.
- Chaque réponse porte un numéro, `X-Request-Id` : donne-le si tu signales un problème.

## <span style="color: #60A5FA;">🔷 Le bot</span>

| Adresse | Rôle |
| --- | --- |
| `GET /me` | Identifiant, nom, pseudo, photo, biographie, statut, préfixe, permissions, nombre et limite de groupes |
| `PATCH /me` | Changer la biographie, 500 caractères au plus, ou le statut : `{"bio": "…", "status": "dnd"}`. Statuts : `online`, `idle`, `dnd`, `invisible` |
| `GET /me/groups` | Ses groupes |
| `GET /me/music` | Sa bibliothèque de musiques |
| `POST /me/music` | Ajouter une musique : le fichier dans le corps (30 Mo au plus), son nom dans `X-File-Name` |
| `DELETE /me/music/{id}` | Supprimer une musique |

Le nom, la photo, le préfixe et les permissions se changent dans le portail.

## <span style="color: #60A5FA;">🔷 Utilisateurs</span>

| Adresse | Rôle |
| --- | --- |
| `GET /users/{id}` | Le profil d'un utilisateur |
| `GET /users/{id}/avatar` | Sa photo |

Le bot ne voit que les personnes avec qui il partage un groupe.

### <span style="color: #60A5FA;">🔶 Messages privés</span>

Il faut la permission `send_direct_messages` et au moins un groupe en commun avec la personne.

| Adresse | Rôle |
| --- | --- |
| `POST /users/{id}/messages` | Écrire à une personne : `{"text": "…", "attachments": [], "reply_to": "…"}`. Seul `text` ou `attachments` est obligatoire |
| `PATCH /users/{id}/messages/{message}` | Modifier un message du bot : `{"text": "…"}` |
| `DELETE /users/{id}/messages/{message}` | Supprimer un message du bot |
| `POST /users/{id}/attachments` | Envoyer un fichier, comme dans un groupe, avant de le joindre au message |
| `POST /users/{id}/typing` | Montrer que le bot écrit |

Un message privé n'accepte ni sondage, ni embed, ni bouton. Dans la réponse, `user` est la personne avec qui le bot parle et `author` celle qui a écrit.

## <span style="color: #60A5FA;">🔷 Groupes</span>

| Adresse | Rôle |
| --- | --- |
| `GET /groups/{groupe}` | Nom, propriétaire, administrateurs (`admin_ids`), nombre de membres et de bots, appel en cours. `permissions` : ce que le propriétaire laisse au bot dans ce groupe |
| `GET /groups/{groupe}/members` | Ses membres, avec leur statut : `online`, `idle`, `dnd` ou `offline`. `admin` : administrateur du groupe. `muted` et `muted_until` : personne muette, et jusqu'à quand. `null` : sans limite |
| `DELETE /groups/{groupe}/members/{id}` | Expulser quelqu'un, avec la permission `remove_members` et l'accord du propriétaire du groupe |
| `GET /groups/{groupe}/bans` | Les personnes bannies : `user`, `banned_by`, `created_at` et `until`. Permission `ban_members` et accord du propriétaire, comme pour les deux suivantes |
| `PUT /groups/{groupe}/bans/{id}` | Bannir un membre : `{"duration": 604800}` |
| `DELETE /groups/{groupe}/bans/{id}` | Débannir |
| `PUT /groups/{groupe}/mutes/{id}` | Rendre muet un membre : `{"duration": 3600}`. Permission `mute_members` et accord du propriétaire |
| `DELETE /groups/{groupe}/mutes/{id}` | Rendre la parole |
| `GET /groups/{groupe}/call` | Les personnes dans l'appel |
| `POST /groups/{groupe}/typing` | Montrer que le bot écrit |
| `DELETE /groups/{groupe}` | Quitter le groupe |

`duration` est un nombre entier de secondes, de `60` à `31536000` (un an). Sans `duration`, il n'y a pas de limite.

## <span style="color: #60A5FA;">🔷 Messages</span>

| Adresse | Rôle |
| --- | --- |
| `POST /groups/{groupe}/messages` | Envoyer un message |
| `GET /groups/{groupe}/messages` | L'historique : `?limit=50&before={message}`. Permission « Lire tous les messages » |
| `GET /groups/{groupe}/messages/{message}` | Un message |
| `PATCH /groups/{groupe}/messages/{message}` | Modifier un message du bot : `{"text": "…"}` |
| `DELETE /groups/{groupe}/messages/{message}` | Supprimer un message du bot, ou de quelqu'un d'autre avec la permission `delete_messages` et l'accord du propriétaire du groupe |
| `PUT /groups/{groupe}/messages/{message}/reactions?emoji=👍` | Réagir |
| `DELETE /groups/{groupe}/messages/{message}/reactions?emoji=👍` | Retirer sa réaction |
| `POST /groups/{groupe}/messages/{message}/poll/end` | Terminer un sondage du bot |

Un message contient du texte, des fichiers ou un sondage :

```json
{
  "text": "Bonjour **tout le monde**",
  "reply_to": "ID_DU_MESSAGE",
  "attachments": ["ID_DU_FICHIER"]
}
```

```json
{
  "poll": {
    "question": "On joue ce soir ?",
    "options": ["Oui", "Non"],
    "multiple": false,
    "duration": 86400
  }
}
```

La durée est en secondes : `60`, `3600`, `14400`, `28800`, `86400`, `259200` ou `604800`.

## <span style="color: #60A5FA;">🔷 Commandes /</span>

| Adresse | Rôle |
| --- | --- |
| `GET /me/commands` | Les commandes du bot |
| `PUT /me/commands` | Remplacer toute la liste |

```json
{
  "commands": [
    {
      "name": "play",
      "description": "Lance un titre",
      "options": [
        { "name": "titre", "description": "Titre ou lien", "type": "text" },
        { "name": "mode", "description": "Lecture", "type": "choice", "choices": ["normal", "boucle"], "required": false }
      ]
    }
  ]
}
```

Types d'option : `text`, `integer`, `number`, `boolean`, `user` et `choice`. Une option est obligatoire si `required` manque.

Quand quelqu'un utilise la commande, le bot reçoit l'événement `command.use` avec `id`, `group_id`, `user`, `command` et `options`.

## <span style="color: #60A5FA;">🔷 Embeds et boutons</span>

Ajoute `embeds` et `buttons` à un message, à son envoi ou à sa modification :

```json
{
  "text": "Qui vient ?",
  "embeds": [
    {
      "title": "Soirée jeux",
      "url": "https://exemple.fr",
      "description": "Tout le monde est **bienvenu**.",
      "color": "#6c00ff",
      "author": { "name": "Mélo", "icon": "https://exemple.fr/i.png", "url": "https://exemple.fr" },
      "fields": [{ "name": "Heure", "value": "20 h", "inline": true }],
      "image": "https://exemple.fr/grande.png",
      "thumbnail": "https://exemple.fr/petite.png",
      "footer": { "text": "À vendredi" },
      "timestamp": 1798000000000
    }
  ],
  "buttons": [
    { "id": "venir:12", "label": "Je viens", "style": "success", "emoji": "👍" },
    { "url": "https://exemple.fr", "label": "Le site" }
  ]
}
```

Tout est facultatif dans un embed, mais il faut au moins un titre, une description, un champ, un auteur, un pied ou une image. Styles d'un bouton : `primary`, `secondary`, `success`, `danger`. `disabled` le bloque.

Avec `PATCH`, ce que tu n'envoies pas ne change pas. Une liste vide retire les embeds ou les boutons.

Un clic envoie l'événement `button.click` avec `id`, `group_id`, `user`, `button` et `message`.

## <span style="color: #60A5FA;">🔷 Répondre à une action</span>

Une commande `/`, un clic et une fenêtre remplie donnent un `id`. Il sert à répondre pendant 15 minutes, 10 fois au plus :

| Adresse | Rôle |
| --- | --- |
| `POST /groups/{groupe}/interactions/{id}/reply` | Répondre, avec la forme d'un message. `"private": true` : seule la personne voit la réponse, en texte ou en embeds |
| `POST /groups/{groupe}/interactions/{id}/update` | Modifier le message du bouton, comme `PATCH` |
| `POST /groups/{groupe}/interactions/{id}/modal` | Ouvrir une fenêtre à remplir, dans les 15 secondes |
| `POST /groups/{groupe}/interactions/{id}/done` | Terminer sans répondre : `{"failed": false}` |

Une fenêtre :

```json
{
  "id": "avis:7",
  "title": "Ton avis",
  "submit": "Envoyer",
  "fields": [
    { "name": "note", "label": "Ta note", "type": "choice", "choices": ["Super", "Bof"] },
    { "name": "texte", "label": "Pourquoi ?", "type": "long_text", "required": false }
  ]
}
```

Types de champ : ceux des commandes, plus `long_text`. Une fois remplie, elle envoie l'événement `modal.submit` avec `id`, `group_id`, `user`, `modal`, `values` et `message`.

## <span style="color: #60A5FA;">🔷 Fichiers</span>

Envoie d'abord le fichier, puis utilise son identifiant dans `attachments` :

```
curl -X POST https://nookup.me/api/bot/v1/groups/ID_DU_GROUPE/attachments \
  -H "Authorization: Bot nkb_ton_jeton" -H "X-File-Name: photo.png" --data-binary @photo.png
```

50 Mo au plus. Un nom avec des accents ou des espaces doit être encodé comme dans une adresse web. Nookup retire les données privées des images et des vidéos, comme le lieu de la prise de vue.

## <span style="color: #60A5FA;">🔷 Événements</span>

Ouvre une connexion WebSocket sur `wss://nookup.me/api/bot/v1/gateway?permissions=send_messages,join_calls`, avec le même en-tête `Authorization`. `permissions` est obligatoire : c'est la liste de ce que ton bot utilise. S'il en manque une dans le portail, la connexion est refusée avec le code `missing_permissions`. Chaque message reçu a cette forme :

```json
{ "event": "message.create", "seq": 12, "data": { } }
```

| Événement | Quand |
| --- | --- |
| `ready` | Le bot est connecté. Donne son profil et ses groupes |
| `message.create`, `message.update`, `message.delete` | Un message est envoyé, modifié ou supprimé |
| `direct_message.create` | Quelqu'un écrit au bot en privé |
| `command.use` | Quelqu'un utilise une commande `/` du bot |
| `button.click` | Quelqu'un clique sur un bouton du bot |
| `modal.submit` | Quelqu'un remplit une fenêtre du bot |
| `reaction.add`, `reaction.remove` | Une réaction est ajoutée ou retirée |
| `poll.vote`, `poll.end` | Quelqu'un vote, ou un sondage se termine |
| `member.join`, `member.leave` | Quelqu'un arrive dans le groupe ou le quitte. `banned` vaut `true` après un bannissement |
| `member.unban` | Quelqu'un est débanni avant la fin de son bannissement |
| `member.mute`, `member.unmute` | Quelqu'un est rendu muet, ou retrouve la parole avant la fin. `until` donne la fin, ou `null` |
| `group.join`, `group.leave`, `group.update` | Le bot est ajouté ou retiré, ou le groupe change |
| `call.start`, `call.update`, `call.end` | Un appel commence, change ou se termine |

Quand le bot bannit, expulse ou rend muet lui-même, il ne reçoit pas l'événement. Nookup envoie un ping toutes les 25 secondes. Les événements manqués pendant une coupure ne sont pas renvoyés.

### <span style="color: #60A5FA;">🔶 Codes de fermeture</span>

| Code | Raison | Se reconnecter ? |
| --- | --- | --- |
| `1001` | Nookup redémarre | Oui |
| `4003` | Le même bot s'est connecté ailleurs | Non |
| `4004` | Le jeton a été renouvelé | Non, prends le nouveau |
| `4005` | Le bot est suspendu | Non |
| `4006` | Le bot est supprimé | Non |
| `4007` | Ses permissions ont changé | Oui, tout de suite |
| `4008` | Le bot lisait trop lentement | Oui |

## <span style="color: #60A5FA;">🔷 Appels</span>

`wss://nookup.me/api/bot/v1/call?g={groupe}` fait entrer le bot dans l'appel. Le son et l'image y passent chiffrés de bout en bout, avec un échange de clés entre les participants. C'est la partie la plus longue à écrire soi-même : passe par un module, ou lis le code en [Rust](https://github.com/Nookup-Team/nookup-rs) ou en [Python](https://github.com/Nookup-Team/nookup-py).

Avec `&speaker=1`, le bot entre seulement pour l'enceinte, sans place dans la room. Un déplacement ou un partage d'écran renvoie alors l'erreur `not_in_room`.

Les déplacements sont de simples messages JSON :

| Message envoyé | Effet |
| --- | --- |
| `{"t":"walk","id":1,"x":700,"y":850}` | Le bot marche jusqu'à l'endroit en contournant les obstacles. À la fin, il reçoit `{"t":"walked","id":1,"x":700,"y":850,"arrived":true}` ; `arrived` vaut `false` si un autre déplacement l'a remplacé ou si le passage est resté bloqué 3 secondes |
| `{"t":"pos","x":700,"y":850}` | Le bot y est placé d'un coup, ou à la place libre la plus proche |
| `{"t":"collisions","furniture":true,"seats":true,"people":false}` | Choisit ce qui bloque le bot. Tout est à `true` au départ, une clé absente ne change pas |

| Code de fermeture | Raison |
| --- | --- |
| `4000`, `4002` | Le bot a rejoint l'appel depuis une autre connexion |
| `4001` | Le bot a quitté l'appel ou en a été retiré |
| `4010` | Il ne restait que des bots |

## <span style="color: #60A5FA;">🔷 Limites</span>

Chaque limite autorise une petite rafale, puis un rythme régulier.

| Action | Rafale | Ensuite |
| --- | --- | --- |
| Toutes les requêtes | 60 | 30 par seconde |
| Messages, par groupe | 5 | 1 par seconde |
| Texte envoyé, par groupe | 8 000 caractères | 400 par seconde |
| Même message, par groupe | 8 | 8 par minute |
| Messages privés, par personne | 5 | 1 par seconde, et 10 en 24 heures sans réponse |
| Personnes contactées en privé | 20 par heure | 200 pour un bot vérifié |
| Fichiers | 20 | 1 toutes les 2 secondes |
| Réactions | 10 | 2 par seconde |
| Expulsions et bannissements, par groupe | 3 | 1 toutes les 10 secondes, et 10 par heure |
| Personnes rendues muettes, par groupe | 5 | 1 toutes les 10 secondes |
| Historique | 20 | 2 par seconde |
| Biographie | 5 | 1 par minute |
| Musiques | 10 | 1 toutes les 10 secondes |
| Connexions aux événements | 10 | 1 toutes les 15 secondes |
| Connexions aux appels | 10 | 1 toutes les 6 secondes |

Les réponses indiquent où tu en es avec `X-RateLimit-Limit`, `X-RateLimit-Remaining` et `X-RateLimit-Reset`. Quand une limite est dépassée, la réponse est une erreur `429` avec le temps à attendre, en secondes, dans `Retry-After` et dans `retry_after`.

> Attends toujours ce délai. Un bot qui reçoit 300 refus en 10 minutes est bloqué pendant 10 minutes.

---

**🚀 N'hésitez pas à nous donner votre avis sur cet article.**
