# <span style="color: #60A5FA;">🤖 Créer un bot</span>

Un bot est un membre de groupe piloté par ton programme. Il envoie des messages, des fichiers et des sondages, répond aux commandes, rejoint les appels et peut gérer une room. Tu l'héberges où tu veux : ton ordinateur, un VPS ou un panel comme Pterodactyl.

Les bots s'écrivent en Rust, en Python ou en Node.js avec le module `nookup`. Tu l'ajoutes à ton projet et il s'occupe du reste : connexion, reconnexion, limites de vitesse et chiffrement des appels.

## <span style="color: #60A5FA;">🔷 1. Créer le bot</span>

1. Dans la page « Projets » du [portail développeurs](https://nookup.me/portal/projects), clique sur « Nouveau bot ».
2. Choisis son pseudo : 3 à 16 caractères, lettres sans accent, chiffres et points. Nookup y ajoute un numéro : « MonBot » devient par exemple `@monbot.4821`. Sa photo, sa bannière et sa description se règlent ensuite dans « Informations générales ».
3. Ouvre « Actions sensibles », crée son jeton et copie-le. Il n'est affiché qu'une fois.

> Le jeton donne le contrôle total du bot. Ne le publie jamais, ne l'envoie à personne et ne le mets pas dans ton code. S'il a fuité, remplace-le dans « Actions sensibles » : l'ancien cesse de marcher aussitôt. Si le bot s'est déjà connecté, un code reçu par e-mail est demandé.

## <span style="color: #60A5FA;">🔷 2. Préparer le projet</span>

Cette page prend l'exemple de Rust. Pour les autres langages, les étapes 2 et 3 sont dans [Le module Python](bots-python.md) et [Le module Node.js](bots-node.md).

Installe [Rust](https://rustup.rs), puis :

```
cargo new mon-bot
cd mon-bot
cargo add nookup
cargo add tokio --features full
```

Crée un fichier `.env` à côté de `Cargo.toml` :

```
NOOKUP_TOKEN=nkb_ton_jeton
```

Si tu utilises Git, ajoute `.env` à ton `.gitignore`.

## <span style="color: #60A5FA;">🔷 3. Écrire le bot</span>

Remplace `src/main.rs` par :

```rust
use nookup::prelude::*;

#[tokio::main]
async fn main() -> Result {
    let mut bot = Bot::from_env()?;
    bot.permissions([Permission::SendMessages]);

    bot.command("ping", |ctx| async move {
        ctx.reply("Pong !").await?;
        Ok(())
    });
    bot.slash("bonjour", "Dit bonjour").run(|ctx| async move {
        ctx.reply(format!("Bonjour {} !", ctx.author().name)).await
    });

    bot.run().await
}
```

`bot.command` répond à un message : `!ping`. `bot.slash` ajoute une commande au menu qui s'ouvre quand on tape `/`. Tu peux utiliser l'un, l'autre ou les deux.

Lance-le avec `cargo run`. La console affiche `[nookup] Connected as …`.

## <span style="color: #60A5FA;">🔷 4. L'ajouter à un groupe</span>

1. Dans le portail, ouvre ton bot, page « Informations générales ».
2. Dans la carte « Inviter le bot », clique sur « Ajouter à un groupe ». Nookup s'ouvre avec la liste des groupes dont tu es propriétaire ou administrateur.
3. Choisis le groupe, puis écris-y `!ping`, ou tape `/` et choisis `bonjour` : le bot répond.

Pour que d'autres l'ajoutent, partage son lien : `https://nookup.me/app/chats?bot=pseudo.du.bot`. Il faut être connecté à Nookup avant de l'ouvrir. Une fois le bot dans un groupe, son profil propose aussi « Ajouter à un groupe ».

Dans tous les cas, seuls le propriétaire et les administrateurs d'un groupe peuvent y ajouter un bot. Seul le propriétaire peut ensuite l'autoriser à supprimer des messages, expulser, bannir ou rendre muet.

- Bot privé : seuls son propriétaire et les membres de son équipe peuvent l'ajouter.
- Bot public : tout le monde peut l'ajouter à ses groupes, avec son lien ou depuis son profil.

Un groupe accepte 5 bots au maximum. Ils ne comptent pas dans la limite de membres.

## <span style="color: #60A5FA;">🔷 Permissions</span>

Tout ce que fait un bot demande une permission. Il faut la donner à deux endroits :

1. Dans le portail, page « Permissions » : coche les permissions dont ton bot a besoin.
2. Dans le code : déclare la même liste avant `bot.run()`.

```rust
bot.permissions([Permission::SendMessages, Permission::JoinCalls, Permission::ShareScreen]);
```

| Dans le portail | Dans le code | Dans l'API | Permet de |
| --- | --- | --- | --- |
| Envoyer des messages | `Permission::SendMessages` | `send_messages` | Écrire, répondre, modifier ses messages, réagir |
| Envoyer des fichiers | `Permission::SendFiles` | `send_files` | Envoyer images, vidéos, sons et documents |
| Créer des sondages | `Permission::CreatePolls` | `create_polls` | Lancer un sondage et le terminer |
| Lire tous les messages | `Permission::ReadAllMessages` | `read_all_messages` | Recevoir tous les messages et lire l'historique. Sans elle : commandes, mentions et réponses au bot |
| Rejoindre les appels | `Permission::JoinCalls` | `join_calls` | Entrer dans un appel, parler, diffuser du son, se déplacer |
| Partager un écran | `Permission::ShareScreen` | `share_screen` | Diffuser une vidéo ou un stream dans un appel |
| Écouter les appels | `Permission::ListenToCalls` | `listen_to_calls` | Recevoir la voix et les écrans partagés. Réservé aux bots vérifiés. Sans elle, le bot apparaît casque coupé dans l'appel |
| Gérer la room | `Permission::ManageRooms` | `manage_rooms` | Changer de salle, utiliser l'enceinte, retirer quelqu'un de l'appel, si le chef de la room l'autorise aussi |
| Envoyer des messages privés | `Permission::SendDirectMessages` | `send_direct_messages` | Écrire en privé aux personnes qui ont un groupe en commun avec lui, et recevoir leurs réponses |
| Supprimer des messages | `Permission::DeleteMessages` | `delete_messages` | Supprimer les messages des autres, si le propriétaire du groupe l'autorise aussi |
| Expulser des membres | `Permission::RemoveMembers` | `remove_members` | Retirer quelqu'un du groupe, si le propriétaire du groupe l'autorise aussi |
| Bannir des membres | `Permission::BanMembers` | `ban_members` | Bannir et débannir, si le propriétaire du groupe l'autorise aussi |
| Rendre muet des membres | `Permission::MuteMembers` | `mute_members` | Rendre muet et rendre la parole, si le propriétaire du groupe l'autorise aussi |

Un nouveau bot a seulement « Envoyer des messages ». Partager un écran et écouter demandent aussi « Rejoindre les appels ». Les membres voient les permissions sur le profil du bot, et les personnes d'un appel sont prévenues quand un bot les écoute.

### <span style="color: #60A5FA;">🔶 Écouter un appel</span>

Seul un bot vérifié peut écouter. Coche « Écouter les appels » avant de demander la vérification : le formulaire te demande alors pourquoi ton bot en a besoin. Tant qu'il n'est pas vérifié, la case reste sans effet. S'il déclare `Permission::ListenToCalls` dans son code, il s'arrête au démarrage avec le code `verification_required`.

### <span style="color: #60A5FA;">🔶 Dans chaque groupe, le propriétaire choisit</span>

Cocher une permission dans le portail ne suffit pas toujours : le propriétaire du groupe peut la décocher chez lui. Il ouvre le groupe, clique sur le bot dans la liste des membres et règle chaque permission. Il peut changer d'avis à tout moment, sans retirer le bot, mais ne peut pas en activer une que tu n'as pas cochée dans le portail.

Le bot continue de tourner. Dans ce groupe, l'action refusée renvoie `permission_refused`, ou `missing_read_permission` pour la lecture. S'il perd une permission d'appel pendant un appel, il en sort et peut y revenir avec ce qu'il lui reste. Prévois ces cas :

```rust
if !ctx.info().await?.permissions.send_files {
    ctx.reply("Le propriétaire du groupe ne me laisse pas envoyer de fichiers.").await?;
}
```

À chaque changement, le bot reçoit l'événement `group.update` avec les permissions du groupe.

### <span style="color: #60A5FA;">🔶 Supprimer les messages des autres</span>

Un bot peut toujours supprimer ses propres messages. Pour ceux des autres, il faut deux accords :

1. La case « Supprimer des messages » dans le portail.
2. L'accord du propriétaire du groupe. Cette permission est décochée au départ. Il peut l'activer en ajoutant le bot, ou plus tard : dans la liste des membres du groupe, il reste appuyé sur le bot (clic droit sur ordinateur), puis choisit « Régler les permissions ».

L'accord vaut pour ce groupe seulement. Il s'arrête si le bot quitte le groupe ou si le groupe change de propriétaire.

Un bot supprime un message à la fois, et seulement ceux de moins de 14 jours. Il n'y a pas de quota par heure, seulement un délai de 0,15 seconde entre deux suppressions, un peu plus quand les serveurs sont très chargés. Tu n'as rien à prévoir dans ton code : si tu en envoies plusieurs d'un coup, elles attendent leur tour et passent une par une. Au-delà de 10 secondes d'attente, l'erreur `deletion_limit` donne le temps à attendre.

Les messages du propriétaire du groupe sont compris dans son accord : le bot peut les supprimer aussi.

### <span style="color: #60A5FA;">🔶 Expulser quelqu'un du groupe</span>

Il faut les deux mêmes accords : la case « Expulser des membres » dans le portail, puis celui du propriétaire du groupe, décoché au départ. Le bot retire alors une personne avec son identifiant :

```rust
ctx.remove_member(&personne.id).await?;
```

La personne est prévenue, et le groupe voit que c'est le bot qui l'a retirée. Rien n'empêche de l'ajouter à nouveau.

- Un bot ne peut jamais expulser le propriétaire du groupe, un administrateur, un autre bot ni lui-même.
- Il expulse 3 personnes de suite, puis une toutes les 10 secondes.
- 10 personnes par heure et par groupe au plus, et 100 par heure dans tous ses groupes. Les bannissements comptent aussi.
- Après 30 personnes en 24 heures dans un groupe, l'accord est retiré et le propriétaire est prévenu.

> Vérifie toujours qui lance ta commande, par exemple avec `ctx.author_is_admin()` : sinon, n'importe quel membre pourrait faire expulser les autres.

### <span style="color: #60A5FA;">🔶 Bannir quelqu'un ou le rendre muet</span>

Là aussi, il faut deux accords : la case dans le portail, puis celui du propriétaire du groupe, décoché au départ. Bannir et rendre muet sont deux permissions séparées.

```rust
use std::time::Duration;

ctx.ban_member(&personne.id, Duration::from_secs(7 * 86_400)).await?;
ctx.unban_member(&personne.id).await?;

ctx.mute_member(&personne.id, None).await?;
ctx.unmute_member(&personne.id).await?;
```

La durée va d'une minute à un an. Avec `None`, il n'y a pas de limite.

- Une personne bannie quitte le groupe. Personne ne peut l'ajouter à nouveau avant la fin du bannissement, même pas le propriétaire : il faut d'abord la débannir.
- Une personne muette ne peut plus écrire, réagir, ni utiliser son micro, sa caméra ou son partage d'écran en appel. Elle peut toujours lire et écouter.
- Un bot ne peut viser ni le propriétaire du groupe, ni un administrateur, ni un bot.
- Les bannissements comptent dans les mêmes limites que les expulsions. Au-delà de 30 personnes en 24 heures dans un groupe, le bot perd les deux accords.
- Un bot rend muettes 5 personnes de suite, puis une toutes les 10 secondes.

`ctx.bans()` donne la liste des personnes bannies.

Il faut le module Rust 0.4 : si ton projet date d'avant, écris `nookup = "0.4"` dans `Cargo.toml`. Si ton code lit `Event::MemberLeave` champ par champ, ajoute `..` à la fin.

### <span style="color: #60A5FA;">🔶 S'il manque une permission</span>

Le bot s'arrête tout de suite et dit laquelle. Par exemple, si « Partager un écran » n'est pas coché dans le portail :

```
Error: This bot cannot start: this permission is turned off in the developer portal: "Share a screen" (share_screen). Turn it on, under Bot > Permissions, then start the bot again. (missing_permissions, HTTP 403)
```

Si le code utilise une fonction sans l'avoir déclarée, le bot s'arrête au moment où il l'utilise, avec le nom de la permission à ajouter. Si tu décoches une permission pendant qu'il tourne, il s'arrête aussi.

N'active que ce dont ton bot a besoin : tu devras justifier chaque permission pour la vérification.

## <span style="color: #60A5FA;">🔷 Vérification</span>

Un nouveau bot peut être dans 20 groupes au maximum. Pour aller plus loin, il doit être vérifié. Dans le portail, la page « Vérification » montre les critères à remplir. Ton bot doit :

- être dans des groupes d'au moins 3 propriétaires différents : plusieurs groupes de la même personne ne comptent qu'une fois ;
- avoir un lien vers ses conditions d'utilisation ;
- avoir un lien vers sa politique de confidentialité, même s'il n'enregistre rien ;
- appartenir à une [équipe](../developpeurs/equipes.md) ;
- être public ;
- ne pas contenir de langage grossier, offensant ou choquant dans son nom, sa description ou ses commandes. C'est vérifié automatiquement. Si un mot normal est refusé par erreur, écris à l'équipe Nookup.

Les deux liens se mettent dans « Informations générales », carte « Liens légaux ».

Quand tout est coché, le bouton « Remplir le formulaire » se débloque. Tu expliques le but de ton bot, pourquoi il a besoin de chaque permission cochée et comment il évite le spam, puis l'équipe Nookup examine ta demande. En attendant sa réponse, tu ne peux pas modifier les permissions. La page disparaît une fois ton bot vérifié.

Un bot vérifié :

- n'a plus de limite de groupes ;
- peut écouter les appels, si la permission est cochée ;
- porte une coche ;
- garde son nom pour lui : aucun autre bot vérifié ne peut le prendre.

Ensuite, changer son pseudo ou ajouter une permission demande l'accord de l'équipe Nookup. Explique-lui pourquoi. Vois [Pseudo d'un bot vérifié](bots-pseudo-verifie.md) et [Permissions d'un bot vérifié](bots-permissions-verifie.md).

## <span style="color: #60A5FA;">🔷 Explorer</span>

Explorer présente les bots que tout le monde peut ajouter à ses groupes. Une fois ton bot vérifié, sa « Page Explorer » apparaît dans le portail. Tu y règles :

- la bannière ;
- la phrase de présentation, la catégorie et la description ;
- jusqu'à 12 commandes à mettre en avant ;
- les liens vers ton site, ton aide et ta politique de confidentialité.

Quand la page te convient, clique sur « Publier dans Explorer » : ton bot y apparaît tout de suite. Tes changements suivants se publient de la même façon.

L'équipe Nookup peut retirer un bot d'Explorer. Il faut alors lui faire une demande pour y revenir.

## <span style="color: #60A5FA;">🔷 Décisions de l'équipe Nookup</span>

À chaque décision (acceptation, refus, suspension, retrait…), le propriétaire de l'application et les administrateurs de son équipe reçoivent un message du compte officiel Nookup.

## <span style="color: #60A5FA;">🔷 La suite</span>

- [Le module Rust](bots-module.md) : messages, fichiers, sondages, événements
- [Le module Python](bots-python.md) : la même chose en Python
- [Le module Node.js](bots-node.md) : la même chose en JavaScript ou en TypeScript
- [Appels et rooms](bots-appels.md) : son, écoute, partage d'écran, enceinte
- [Héberger un bot](bots-hebergement.md) : Pterodactyl, Pelican, VPS
- [L'API des bots](bots-api.md) : chaque adresse, les événements et les limites
- [Codes d'erreur](bots-erreurs.md) : ce qu'ils veulent dire et comment les corriger

---

**🚀 N'hésitez pas à nous donner votre avis sur cet article.**
