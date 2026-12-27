# <span style="color: #60A5FA;">🦀 Le module Rust</span>

Si tu débutes, commence par [Créer un bot](bots.md). Le code du module est sur [GitHub](https://github.com/Nookup-Team/nookup-rs).

Avant `bot.run()`, déclare ce que ton bot utilise avec `bot.permissions([...])`, et coche la même chose dans le portail. Sans ça, il s'arrête en disant ce qui manque. Voir [Permissions](bots.md).

## <span style="color: #60A5FA;">🔷 Répondre à une commande</span>

```rust
bot.command("bonjour", |ctx| async move {
    ctx.reply(format!("Salut **{}** !", ctx.author().name)).await?;
    Ok(())
});
```

La commande se lance avec le préfixe choisi dans le portail : `!bonjour`. Les majuscules ne comptent pas.

`ctx` contient tout ce qui concerne le message reçu :

| | |
| --- | --- |
| `ctx.message` | Le message : `text`, `author`, `attachments`, `reply_to`… |
| `ctx.author()` | Son auteur : `id`, `name`, `username`, `avatar_url` |
| `ctx.rest` | Le texte écrit après la commande |
| `ctx.args` | Le même texte, découpé à chaque espace |
| `ctx.id` | L'identifiant du groupe |

Et tout ce que le bot peut faire dans ce groupe :

| | |
| --- | --- |
| `ctx.reply(…)` | Répondre au message |
| `ctx.send(…)` | Envoyer un message dans le groupe |
| `ctx.react("👍")` | Réagir au message |
| `ctx.edit(id, "texte")` | Modifier un message du bot |
| `ctx.delete(id)` | Supprimer un message du bot, ou de quelqu'un d'autre avec l'accord du propriétaire du groupe |
| `ctx.delete_message()` | Supprimer le message reçu, avec `Permission::DeleteMessages` et le même accord |
| `ctx.typing()` | Montrer que le bot écrit |
| `ctx.info()` | Le groupe : nom, nombre de membres, propriétaire |
| `ctx.members()` | La liste des membres |
| `ctx.remove_member(id)` | Expulser quelqu'un, avec `Permission::RemoveMembers` et l'accord du propriétaire du groupe |
| `ctx.ban_member(id, durée)` | Bannir quelqu'un, avec `Permission::BanMembers` et le même accord. `None` : sans limite de durée |
| `ctx.unban_member(id)` | Débannir |
| `ctx.bans()` | Les personnes bannies |
| `ctx.mute_member(id, durée)` | Rendre muet, avec `Permission::MuteMembers` et le même accord |
| `ctx.unmute_member(id)` | Rendre la parole |
| `ctx.author_is_owner()` | L'auteur est-il le propriétaire du groupe ? |
| `ctx.author_is_admin()` | L'auteur est-il administrateur ou propriétaire du groupe ? |
| `ctx.join_call()` | Rejoindre l'appel |
| `ctx.join_call_deafened()` | Rejoindre l'appel casque coupé |
| `ctx.join_call_for_speaker()` | Rejoindre l'appel seulement pour l'enceinte, sans place dans la room |
| `ctx.leave()` | Quitter le groupe |

## <span style="color: #60A5FA;">🔷 Commandes /</span>

Quand quelqu'un tape `/` dans un groupe, Nookup montre les commandes de tous les bots du groupe, avec leur description. La personne en choisit une, remplit ses options et l'envoie. Seul ton bot la reçoit.

```rust
bot.slash("play", "Lance un titre")
    .text("titre", "Titre ou lien")
    .integer("volume", "De 0 à 100").optional()
    .choice("mode", "Lecture", ["normal", "boucle"]).optional()
    .run(|ctx| async move {
        let volume = ctx.integer("volume").unwrap_or(50);
        ctx.reply(format!("Je lance {} à {volume} %", ctx.text("titre"))).await
    });
```

Le module envoie la liste à Nookup à chaque démarrage : tu n'as rien à enregistrer. Une commande retirée du code disparaît du menu.

| Option | Ce que la personne remplit | La lire |
| --- | --- | --- |
| `.text(nom, description)` | Un texte | `ctx.text(nom)` |
| `.integer(nom, description)` | Un nombre entier | `ctx.integer(nom)` |
| `.number(nom, description)` | Un nombre, même à virgule | `ctx.number(nom)` |
| `.boolean(nom, description)` | Oui ou non | `ctx.boolean(nom)` |
| `.member(nom, description)` | Un membre du groupe | `ctx.member(nom)` |
| `.choice(nom, description, [...])` | Un choix de la liste | `ctx.text(nom)` |

Une option est obligatoire, sauf si `.optional()` la suit. Mets les obligatoires en premier. Quand une option est vide, `text` donne un texte vide, `boolean` donne `false` et les autres donnent `None`. Nookup vérifie les valeurs avant de les envoyer.

Pour répondre :

| | |
| --- | --- |
| `ctx.reply(…)` | Tout le groupe voit la réponse, avec le nom de la commande et de la personne. Texte, fichiers ou sondage |
| `ctx.reply_private("…")` | Seule la personne qui a tapé la commande voit la réponse. Texte seulement, effacé quand elle recharge Nookup |

Tu as 15 minutes et 10 réponses par utilisation. Le reste de `ctx` marche comme pour `bot.command` : `ctx.send`, `ctx.members`, `ctx.join_call`…

> Une commande a un nom en minuscules, sans espace, de 32 caractères au plus. Un bot peut avoir 50 commandes de 10 options. Si quelque chose ne va pas, il s'arrête au démarrage et dit quoi corriger.

## <span style="color: #60A5FA;">🔷 Embeds</span>

Un embed est un cadre avec un titre, un texte, des champs et des images.

```rust
let embed = Embed::new()
    .title("Soirée jeux")
    .description("Tout le monde est **bienvenu**.")
    .color(0x6C00FF)
    .inline_field("Jour", "Vendredi")
    .inline_field("Heure", "20 h")
    .image("https://exemple.fr/soiree.png")
    .footer("Organisé par Mélo");
ctx.send(embed).await?;
```

Il existe aussi `url`, `author`, `author_icon`, `author_url`, `field`, `thumbnail`, `footer_icon`, `timestamp` et `now`. Pour ajouter un texte au-dessus : `NewMessage::text("…").embed(embed)`.

Un message accepte 5 embeds et 6 000 caractères dans ses embeds. Une image est une adresse publique en `https://`, de 5 Mo au plus. Nookup la charge à la place des utilisateurs : le site d'origine ne voit pas leur adresse IP.

## <span style="color: #60A5FA;">🔷 Boutons</span>

```rust
bot.command("vote", |ctx| async move {
    let message = NewMessage::text("On commande des pizzas ?")
        .button(Button::new("vote:oui", "Oui").success())
        .button(Button::new("vote:non", "Non").danger())
        .button(Button::link("https://exemple.fr/carte", "La carte"));
    ctx.reply(message).await?;
    Ok(())
});

bot.button("vote", |ctx| async move {
    ctx.reply(format!("{} vote {}", ctx.user.name, ctx.arg)).await
});
```

L'identifiant du bouton relie les deux. Ce qui suit les deux-points est libre et se lit dans `ctx.arg` : ici `oui` ou `non`. Range dedans ce dont tu as besoin, comme un numéro. Les boutons d'anciens messages marchent ainsi encore après un redémarrage du bot.

Couleurs : violet par défaut, `.secondary()` pour gris, `.success()` pour vert, `.danger()` pour rouge. Il existe aussi `.emoji("👍")` et `.disabled()`. Un message accepte 15 boutons.

Tout le monde dans le groupe peut cliquer. Pour une action sensible, vérifie qui clique avec `ctx.user.id` ou `ctx.author_is_owner()`.

Pour répondre à un clic, comme à une commande `/` :

| | |
| --- | --- |
| `ctx.reply(…)` | Répondre dans le groupe |
| `ctx.reply_private(…)` | Répondre à cette personne seulement : texte ou embeds |
| `ctx.update(…)` | Remplacer le message du bouton : texte, embeds et boutons |
| `ctx.open_modal(…)` | Ouvrir une fenêtre à remplir |
| `ctx.message` | Le message qui porte le bouton |

`ctx.update` et `ctx.edit` remplacent tout : pour garder des boutons, remets-les dans le nouveau message.

## <span style="color: #60A5FA;">🔷 Fenêtres à remplir (modals)</span>

```rust
bot.slash("avis", "Donne ton avis").run(|ctx| async move {
    ctx.open_modal(
        Modal::new("avis", "Ton avis")
            .choice("note", "Ta note", ["Super", "Bien", "Bof"])
            .long_text("texte", "Pourquoi ?").placeholder("Dis-nous tout").optional(),
    ).await
});

bot.modal("avis", |ctx| async move {
    ctx.reply(format!("{} a répondu : {}", ctx.user.name, ctx.text("note"))).await
});
```

Champs possibles : `text`, `long_text`, `integer`, `number`, `boolean`, `member` et `choice`. Juste après un champ, tu peux ajouter `.optional()`, `.placeholder("…")`, `.value("…")` ou `.help("…")`. Les réponses se lisent comme les options d'une commande `/`.

Une fenêtre s'ouvre une seule fois, dans les 15 secondes qui suivent une commande `/` ou un clic. Elle ne peut pas s'ouvrir après `!commande`, ni après une autre fenêtre. Elle a 10 champs au plus. Si la personne la ferme, le bot ne reçoit rien.

> Ne demande jamais de mot de passe, de code reçu par message ni de numéro de carte. Un bot qui le fait est supprimé.

## <span style="color: #60A5FA;">🔷 Mise en forme</span>

Les messages acceptent le même Markdown que ceux des utilisateurs : `**gras**`, `*italique*`, listes, liens et blocs de code. Un message contient 2 000 caractères au plus.

Pour mentionner quelqu'un, utilise `ctx.author().mention()`.

## <span style="color: #60A5FA;">🔷 Fichiers, images et vidéos</span>

```rust
ctx.reply(NewMessage::text("Voilà la photo.").file("chat.png")).await?;
ctx.send(NewMessage::text("Le rapport").bytes("rapport.txt", contenu)).await?;
```

`file` lit un fichier du disque, `bytes` envoie un contenu créé par le bot. Un message accepte 10 fichiers de 50 Mo chacun.

> N'envoie jamais un fichier dont le nom vient d'un utilisateur : il pourrait demander ceux de ta machine.

## <span style="color: #60A5FA;">🔷 Sondages</span>

```rust
let sondage = NewPoll::new("On se voit quand ?", ["Vendredi", "Samedi", "Dimanche"])
    .multiple()
    .lasting(PollDuration::OneDay);
ctx.send(sondage).await?;
```

De 1 à 10 choix. `multiple()` autorise plusieurs réponses. Les durées possibles vont d'une minute à sept jours.

## <span style="color: #60A5FA;">🔷 Tous les messages</span>

```rust
bot.on_message(|ctx| async move {
    if ctx.message.mentions_me {
        ctx.reply("Écris `!aide` pour voir mes commandes.").await?;
    }
    Ok(())
});
```

Cette fonction reçoit les messages qui ne sont pas des commandes. Sans la permission « Lire tous les messages », ce sont seulement les mentions, les réponses au bot et les commandes inconnues. Le bot ne reçoit jamais ses propres messages.

## <span style="color: #60A5FA;">🔷 Messages privés</span>

Un bot peut écrire en privé à une personne s'ils ont au moins un groupe en commun. Coche « Envoyer des messages privés » dans le portail et déclare `Permission::SendDirectMessages`, avec la version 0.3.3 du module ou une plus récente.

```rust
bot.slash("rappel", "Reçois un rappel en privé").run(|ctx| async move {
    ctx.client.send_direct(&ctx.author().id, "N'oublie pas la soirée !").await?;
    ctx.reply_private("C'est envoyé en privé.").await
});

bot.on_direct_message(|dm| async move {
    dm.reply(format!("Tu as écrit : {}", dm.message.text)).await?;
    Ok(())
});
```

`on_direct_message` reçoit tout ce qu'une personne écrit au bot en privé. Les commandes `!` et `/` ne marchent que dans les groupes.

Un message privé accepte du texte et des fichiers, mais pas de sondage, d'embed ni de bouton. Pour le modifier ou le supprimer : `ctx.client.http.edit_direct_message(...)` et `delete_direct_message(...)`.

Le bot ne peut pas écrire à quelqu'un qui l'a bloqué ou qui n'accepte pas les messages privés d'inconnus. L'API répond alors `direct_message_refused`. Le propriétaire d'un groupe peut aussi retirer cette permission : ce groupe ne compte plus comme groupe en commun.

Pour éviter le spam :

- 10 messages au plus en 24 heures à une personne qui ne répond pas ;
- 20 personnes par heure, ou 200 pour un bot vérifié. Celles qui ont écrit au bot depuis moins de 24 heures ne comptent pas.

## <span style="color: #60A5FA;">🔷 Les autres événements</span>

```rust
bot.on_event(|client, event| async move {
    match event {
        Event::GroupJoin { group, .. } => {
            client.group(&group.id).send("Merci de m'avoir ajouté !").await?;
        }
        Event::CallStart { group_id, .. } => println!("Appel ouvert dans {group_id}"),
        _ => {}
    }
    Ok(())
});
```

La liste complète est dans [L'API des bots](bots-api.md#-événements). Garde toujours la ligne `_ => {}` : de nouveaux événements peuvent s'ajouter.

`on_ready` se lance à chaque connexion du bot.

## <span style="color: #60A5FA;">🔷 Agir sans attendre un message</span>

`bot.client()` donne accès à Nookup depuis n'importe où, par exemple pour un message régulier :

```rust
let client = bot.client();
tokio::spawn(async move {
    loop {
        tokio::time::sleep(std::time::Duration::from_secs(3600)).await;
        if let Err(e) = client.group("ID_DU_GROUPE").send("Pensez à boire !").await {
            eprintln!("{e}");
        }
    }
});
```

## <span style="color: #60A5FA;">🔷 Statut</span>

```rust
bot.status(Status::Dnd); // au démarrage

bot.slash("pause", "Met le bot en veille").run(|ctx| async move {
    ctx.client.set_status(Status::Idle).await?;
    ctx.reply_private("À plus tard.").await
});
```

| | |
| --- | --- |
| `Status::Online` | En ligne |
| `Status::Idle` | En veille |
| `Status::Dnd` | Ne pas déranger |
| `Status::Invisible` | Le bot paraît hors ligne, mais marche normalement |

Le statut change seulement ce que voient les utilisateurs : le bot reçoit toujours ses messages et ses commandes. Il reste le même après un redémarrage, sauf si le code en choisit un avec `bot.status`. Un bot arrêté est toujours affiché hors ligne.

Tu peux changer 5 fois de suite, puis une fois toutes les 30 secondes. N'en fais pas une animation. Il faut le module 0.3.1 ou plus récent : lance `cargo update` si besoin.

## <span style="color: #60A5FA;">🔷 Informations sur le bot</span>

```rust
let moi = client.http.me().await?;
println!("{} (@{}), id {}, dans {} groupes", moi.name, moi.username, moi.id, moi.group_count);
```

`me` donne aussi la photo (`avatar_url`), la biographie, le statut, le préfixe, les permissions, la limite de groupes et si le bot est vérifié. `client.http.groups()` liste ses groupes.

## <span style="color: #60A5FA;">🔷 Gérer les erreurs</span>

Chaque appel renvoie un `Result`. Avec `?`, l'erreur s'affiche dans la console et le bot continue de marcher. Pour réagir à une erreur précise, regarde son code :

```rust
match ctx.join_call().await {
    Ok(appel) => { appel.play("intro.mp3").await?; }
    Err(e) if e.code() == Some("no_active_call") => {
        ctx.reply("Lance un appel d'abord.").await?;
    }
    Err(e) => return Err(e),
}
```

`bot.on_error(|e| …)` remplace l'affichage dans la console. Les codes sont expliqués dans [Codes d'erreur](bots-erreurs.md).

Le module attend et réessaie tout seul quand le bot va un peu trop vite. Il se reconnecte aussi tout seul après une coupure. `run` ne s'arrête que si le bot ne peut plus marcher : jeton refusé, bot suspendu ou supprimé, ou même bot lancé ailleurs.

## <span style="color: #60A5FA;">🔷 Exemples complets</span>

Le dépôt contient trois [exemples](https://github.com/Nookup-Team/nookup-rs/tree/main/examples) : `ping` (le plus petit bot), `music` (un bot musical) et `tour` (une commande par fonction).

---

**🚀 N'hésitez pas à nous donner votre avis sur cet article.**
