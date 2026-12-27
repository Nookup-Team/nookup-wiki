# <span style="color: #60A5FA;">⚠️ Codes d'erreur des bots</span>

Toutes les erreurs de l'API ont la même forme :

```json
{
  "error": {
    "code": "rate_limited",
    "message": "You are sending requests too fast. Wait for the delay given in retry_after, then try again.",
    "status": 429,
    "retry_after": 1.4,
    "request_id": "4f1c9a…"
  }
}
```

- `code` ne change jamais : c'est lui que ton programme doit regarder.
- `message` explique l'erreur en anglais. Il peut changer.
- `status` est le statut HTTP.
- `retry_after` n'existe que pour les limites : le nombre de secondes à attendre.
- `request_id` nous aide à retrouver la requête si tu nous signales un problème.

`erreur.code()` donne le code avec le module Rust, `erreur.code` avec les modules Python et Node.js.

## <span style="color: #60A5FA;">🔷 Jeton et accès</span>

| Code | Statut | Ce que ça veut dire | Que faire |
| --- | --- | --- | --- |
| `missing_token` | 401 | La requête n'a pas de jeton | Ajoute l'en-tête `Authorization: Bot TON_JETON`. Le mot `Bot` est obligatoire |
| `invalid_token` | 401 | Le jeton est faux ou a été renouvelé | Copie le jeton actuel depuis le portail |
| `bot_suspended` | 403 | L'équipe Nookup a suspendu le bot | Lis le message du compte officiel Nookup, qui donne la raison |
| `missing_permissions` | 403 | Au démarrage : le code déclare des permissions décochées dans le portail. `missing` donne leurs noms | Coche-les dans le portail, page Permissions, puis relance le bot |
| `verification_required` | 403 | Le bot veut écouter les appels sans être vérifié | Retire `Permission::ListenToCalls` du code en attendant la vérification |
| `invalid_permissions` | 400 | Au démarrage : le code ne déclare aucune permission, ou un nom inconnu | Utilise le module 0.2 ou plus récent, avec `bot.permissions([...])` |

## <span style="color: #60A5FA;">🔷 Vitesse</span>

| Code | Statut | Ce que ça veut dire | Que faire |
| --- | --- | --- | --- |
| `rate_limited` | 429 | Le bot va trop vite | Attends `retry_after` secondes. Le module le fait pour toi |
| `temporarily_blocked` | 429 | Le bot a continué malgré de nombreux refus : il est bloqué 10 minutes | Cherche la boucle qui envoie des requêtes sans attendre |
| `duplicate_message` | 429 | Le bot répète le même message dans ce groupe | Attends, ou change le message |

## <span style="color: #60A5FA;">🔷 Requête mal formée</span>

| Code | Statut | Ce que ça veut dire | Que faire |
| --- | --- | --- | --- |
| `invalid_json` | 400 | Le corps n'est pas du JSON valide | Vérifie les guillemets et les virgules |
| `invalid_request` | 400 | Une valeur manque ou n'est pas du bon type | Lis `message`, puis compare avec [L'API des bots](bots-api.md) |
| `payload_too_large` | 413 | Le corps de la requête est trop gros | Raccourcis-le. Les fichiers passent par `/attachments` |
| `unknown_route` | 404 | L'adresse n'existe pas | Vérifie le chemin et la méthode (`GET`, `POST`…) |

## <span style="color: #60A5FA;">🔷 Introuvable</span>

| Code | Statut | Ce que ça veut dire | Que faire |
| --- | --- | --- | --- |
| `group_not_found` | 404 | Le groupe n'existe pas, ou le bot n'y est plus | Vérifie l'identifiant et que le bot est membre du groupe |
| `user_not_found` | 404 | L'utilisateur n'existe pas, ou ne partage aucun groupe avec le bot | Un bot ne voit que les membres de ses groupes |
| `message_not_found` | 404 | Le message n'est pas dans ce groupe, ou a été supprimé | Vérifie que le groupe et le message vont ensemble |
| `poll_not_found` | 404 | Ce message ne contient pas de sondage | Utilise l'identifiant du message qui porte le sondage |
| `music_not_found` | 404 | La musique n'est pas dans la bibliothèque du bot | Relis la liste avec `GET /me/music` |
| `avatar_not_found` | 404 | L'utilisateur n'a pas de photo | Affiche une image par défaut |

## <span style="color: #60A5FA;">🔷 Messages et sondages</span>

| Code | Statut | Ce que ça veut dire | Que faire |
| --- | --- | --- | --- |
| `invalid_message` | 400 | Le message est vide ou dépasse 2 000 caractères | Coupe-le en plusieurs messages, ou envoie un fichier texte |
| `invalid_reply` | 400 | Le message auquel tu réponds n'existe pas dans ce groupe | Envoie le message sans `reply_to` |
| `invalid_attachments` | 400 | Plus de 10 fichiers, ou un fichier inconnu ou déjà utilisé | Envoie chaque fichier de nouveau avant de l'utiliser |
| `not_your_message` | 403 | Le bot veut modifier le message de quelqu'un d'autre | Il ne peut modifier que les siens |
| `permission_refused` | 403 | Le propriétaire du groupe a décoché cette permission pour ce groupe | `missing` dit laquelle. Demande-lui de la réactiver : appui long ou clic droit sur le bot dans la liste des membres, puis « Régler les permissions ». Sinon, fais autrement |
| `deletion_not_allowed` | 403 | Le propriétaire du groupe n'a pas autorisé le bot à supprimer des messages, ou l'accord a été retiré | Demande-lui de l'activer : appui long ou clic droit sur le bot dans la liste des membres, puis « Régler les permissions ». `permissions.delete_messages` du groupe dit si c'est fait |
| `message_too_old` | 403 | Le message a plus de 14 jours | Un bot ne peut plus le supprimer |
| `direct_message_refused` | 403 | La personne n'accepte pas les messages privés de ce bot | N'insiste pas. Réponds-lui dans le groupe |
| `direct_message_limit` | 429 | Trop de messages privés sans réponse, ou trop de personnes contactées en une heure | Attends `retry_after` secondes, ou que la personne réponde |
| `invalid_direct_message` | 400 | Un message privé contient un sondage, un embed ou un bouton | Envoie seulement du texte et des fichiers |
| `deletion_limit` | 429 | Trop de suppressions en attente, plus de 10 secondes | Attends `retry_after` secondes |
| `removal_not_allowed` | 403 | Le propriétaire du groupe n'a pas autorisé le bot à expulser des membres, ou l'accord a été retiré | Demande-lui de l'activer : appui long ou clic droit sur le bot dans la liste des membres, puis « Régler les permissions ». `permissions.remove_members` du groupe dit si c'est fait |
| `member_not_removable` | 403 | La personne est le propriétaire du groupe, un administrateur, ou c'est un bot | Un bot ne peut pas les expulser, les bannir ni les rendre muets |
| `removal_limit` | 429 | Trop d'expulsions ou de bannissements | Attends `retry_after` secondes |
| `moderation_not_allowed` | 403 | Le propriétaire du groupe n'a pas autorisé le bot à bannir ou à rendre muet, ou l'accord a été retiré | Demande-lui de l'activer : appui long ou clic droit sur le bot dans la liste des membres, puis « Régler les permissions ». `permissions.ban_members` et `permissions.mute_members` du groupe disent si c'est fait |
| `invalid_duration` | 400 | La durée ne convient pas | Un nombre entier de secondes, de 60 à 31536000. N'envoie rien pour ne pas mettre de limite |
| `not_banned` | 404 | La personne n'est pas bannie de ce groupe, ou ne l'est plus | Rien à faire |
| `not_muted` | 404 | La personne n'est pas muette dans ce groupe, ou ne l'est plus | Rien à faire |
| `mute_limit` | 429 | Trop de personnes rendues muettes | Attends `retry_after` secondes |
| `missing_permission` | 403 | L'action demande une permission décochée. `missing` donne son nom | Coche-la dans le portail, page Permissions |
| `missing_read_permission` | 403 | L'action demande la permission « Lire tous les messages » | Active-la dans le portail, page Permissions |
| `invalid_poll` | 400 | La question, les choix ou la durée ne conviennent pas | Question de 300 caractères, 1 à 10 choix de 55 caractères, et une durée de la liste |
| `poll_closed` | 409 | Le sondage est déjà terminé | Rien à faire |
| `invalid_reaction` | 400 | Ce n'est pas un emoji | Envoie un seul emoji |
| `reaction_limit` | 409 | Le message a déjà le maximum de réactions | Reprends un emoji déjà présent |
| `reaction_forbidden` | 403 | Le bot ne peut pas réagir à ce message | Rien à faire |
| `invalid_bio` | 400 | La biographie dépasse 500 caractères | Raccourcis-la |
| `invalid_status` | 400 | Le statut n'existe pas | Utilise `online`, `idle`, `dnd` ou `invisible` |

## <span style="color: #60A5FA;">🔷 Commandes /, boutons et fenêtres</span>

| Code | Statut | Ce que ça veut dire | Que faire |
| --- | --- | --- | --- |
| `invalid_commands` | 400 | La liste des commandes contient une erreur | `message` dit quelle commande et pourquoi : nom, description, type d'option ou ordre |
| `command_not_found` | 404 | L'utilisation n'existe pas, vient d'un autre bot ou a plus de 15 minutes | Réponds plus vite, ou envoie un message normal |
| `invalid_embed` | 400 | Un embed contient une erreur | `message` dit lequel et pourquoi : longueur, couleur ou adresse d'image |
| `invalid_buttons` | 400 | Un bouton contient une erreur | Il faut un texte ou un emoji, et soit un `id` sans espace, soit une adresse |
| `invalid_modal` | 400 | La fenêtre contient une erreur | `message` dit quel champ et pourquoi |
| `modal_not_allowed` | 409 | La fenêtre arrive trop tard, une deuxième fois, ou après une autre fenêtre | Ouvre-la en premier, avant tout travail long |
| `too_many_replies` | 409 | Le bot a déjà répondu 10 fois à cette utilisation | Envoie la suite avec un message normal |
| `invalid_private_reply` | 400 | Une réponse privée contient un fichier, un sondage, des boutons, ou un texte vide ou trop long | Envoie seulement un texte de 2 000 caractères au plus, ou des embeds |

## <span style="color: #60A5FA;">🔷 Fichiers et musiques</span>

| Code | Statut | Ce que ça veut dire | Que faire |
| --- | --- | --- | --- |
| `invalid_file` | 400 | Le fichier ou son nom est mal envoyé | Mets le contenu brut dans le corps et le nom dans `X-File-Name` |
| `length_required` | 411 | La taille manque, ou le fichier est vide | Envoie l'en-tête `Content-Length` |
| `file_too_large` | 413 | Le fichier dépasse 50 Mo | Compresse-le, ou envoie un lien |
| `unreadable_file` | 422 | Nookup n'a pas pu retirer les données privées du fichier | Le fichier est abîmé : enregistre-le de nouveau |
| `upload_aborted` | 400 | L'envoi a été coupé | Recommence |
| `invalid_audio` | 422 | Ce fichier audio est illisible | Convertis-le en MP3 |
| `music_limit` | 409 | La bibliothèque du bot est pleine | Supprime une musique |

## <span style="color: #60A5FA;">🔷 Appels</span>

| Code | Statut | Ce que ça veut dire | Que faire |
| --- | --- | --- | --- |
| `no_active_call` | 409 | Il n'y a pas d'appel dans ce groupe | Demande à quelqu'un de le lancer, ou attends l'événement `call.start` |
| `call_not_joined` | 409 | Le bot veut envoyer de la vidéo sans être dans l'appel | Rejoins d'abord l'appel |
| `not_in_room` | dans l'appel | Le bot est entré seulement pour l'enceinte et veut se déplacer ou partager son écran | Rejoins l'appel sans `speaker=1` |

## <span style="color: #60A5FA;">🔷 Problème de notre côté</span>

| Code | Statut | Ce que ça veut dire | Que faire |
| --- | --- | --- | --- |
| `server_error` | 500 | Quelque chose a échoué chez Nookup | Réessaie dans un moment. Si ça dure, envoie-nous le `request_id` |

## <span style="color: #60A5FA;">🔷 Erreurs des modules</span>

Ces erreurs viennent du module, sans passer par l'API. Elles n'ont pas de code. Le tableau donne les noms en Rust. En Python et en Node.js, ce sont `ConfigError`, `NetworkError`, `MediaError`, `CallClosed`, `NotRoomManager` et `MissingPermission`.

| Erreur | Ce que ça veut dire | Que faire |
| --- | --- | --- |
| `Error::Config` | Un réglage manque, le jeton a changé, ou le bot tourne déjà ailleurs | Lis le message : il dit quoi corriger |
| `Error::Network` | Nookup est injoignable | Vérifie la connexion de la machine. Le bot se reconnecte tout seul |
| `Error::Media` | Un son ou une vidéo est illisible, ou ffmpeg manque | Vérifie le fichier ou le lien, et que `ffmpeg` se lance |
| `Error::CallClosed` | L'appel est terminé, ou le bot n'y est plus | Rejoins un nouvel appel |
| `The room chief cannot be removed from the call.` | Le bot a voulu retirer le chef de la room | Vérifie la personne avant d'appeler `kick` |
| `Error::NotRoomManager` | Le chef de la room n'a pas autorisé le bot | Demande-lui de le faire dans les réglages de la room |
| `Error::MissingPermission` | Le code utilise une fonction sans l'avoir déclarée | Ajoute la permission à `bot.permissions([...])` et coche-la dans le portail |
| `Error::Other` | Une erreur de ton propre code | Lis le message |

---

**🚀 N'hésitez pas à nous donner votre avis sur cet article.**
