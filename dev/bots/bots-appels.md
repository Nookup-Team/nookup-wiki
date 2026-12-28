# <span style="color: #60A5FA;">📞 Appels et rooms</span>

Un bot peut rejoindre l'appel d'un groupe, y diffuser du son, partager un écran, écouter et se déplacer dans la room. Il ne peut pas lancer un appel : une personne doit déjà y être. S'il reste seul, il est retiré au bout de 30 secondes.

Les appels sont chiffrés de bout en bout, avec les bots aussi. Le module s'en occupe.

Dans le portail et dans `bot.permissions([...])`, il faut `Permission::JoinCalls` pour entrer dans un appel. Ajoute `Permission::ShareScreen` pour partager un écran, `Permission::ListenToCalls` pour écouter et `Permission::ManageRooms` pour gérer la room. Détails dans [Permissions](bots.md).

## <span style="color: #60A5FA;">🔷 Avant de commencer</span>

Installe [ffmpeg](https://ffmpeg.org/download.html) sur la machine du bot : il lit les sons et les vidéos. S'il n'est pas dans le `PATH`, donne son chemin dans la variable `NOOKUP_FFMPEG`. Les eggs Nookup l'ont déjà.

## <span style="color: #60A5FA;">🔷 Diffuser du son</span>

```rust
bot.command("musique", |ctx| async move {
    let appel = ctx.join_call().await?;
    appel.play("musique.mp3").await?;
    Ok(())
});
```

`play` accepte un fichier ou un lien direct vers un son ou une radio. Un nouveau son remplace le précédent.

```rust
let son = appel.play(Audio::url(&ctx.rest)).await?;
son.pause();
son.resume();
son.set_volume(0.5);
son.stop();
son.finished().await;
```

| Source | Usage |
| --- | --- |
| `Audio::file("son.mp3")` | Un fichier de ta machine |
| `Audio::url("https://…")` | Un lien |
| `Audio::samples(…)` | Un son calculé par le bot : 48 000 valeurs par seconde, mono, 16 bits |
| `Audio::stream(…)` | Un son qui arrive petit à petit, comme une voix de synthèse |

> Quand le lien vient d'un utilisateur, utilise toujours `Audio::url` : il refuse les fichiers de ta machine. Un lien peut quand même viser une adresse de ton réseau local : sur une machine partagée, n'accepte que les sites que tu connais.

## <span style="color: #60A5FA;">🔷 Écouter</span>

Il faut un bot [vérifié](bots.md) et la permission « Écouter les appels ». Un bot non vérifié peut rejoindre un appel, parler et partager un écran, mais il ne reçoit ni les voix ni les écrans des autres.

Nookup prévient chaque personne de l'appel qu'il écoute et peut enregistrer : une fenêtre s'ouvre quand elle entre dans un appel où ton bot écoute, quand ton bot arrive et quand il rallume son casque. L'appel affiche aussi « Ton bot écoute » tant que c'est le cas. C'est automatique et ça ne se désactive pas. Si ton bot n'a pas besoin d'entendre, laisse la permission décochée ou garde son casque coupé : il n'y aura pas d'avertissement.

```rust
let mut voix = appel.listen()?;
while let Some(v) = voix.recv().await {
    println!("{} : {} échantillons", v.from.id, v.samples.len());
}
```

Chaque morceau dit qui parle (`v.from.id`) et contient le son décodé, en 48 000 valeurs par seconde, mono.

### <span style="color: #60A5FA;">🔶 Avec le chat de proximité</span>

`listen` donne toutes les voix à plein volume, où que soient les gens. Pour que le bot entende comme une personne dans la room, utilise `listen_nearby` :

```rust
let mut voix = appel.listen_nearby()?;
```

Quand le chat de proximité est actif, une voix baisse avec la distance et on ne reçoit plus rien au-delà de 900. Déplace le bot avec `walk_to` pour qu'il entende mieux quelqu'un. Quand le chat de proximité est coupé, `listen_nearby` donne tout à plein volume, comme `listen`.

`appel.proximity()` dit s'il est actif : c'est le chef de la room qui choisit, et sinon il s'active à partir de 5 participants. La voix de ton bot baisse aussi avec la distance pour les autres.

> Si ton bot enregistre ou transcrit, explique en plus dans un message ce que tu gardes, combien de temps et pourquoi. Un bot qui le cache est supprimé.

## <span style="color: #60A5FA;">🔷 Couper son micro et son casque</span>

```rust
appel.set_muted(true)?;     // plus personne ne l'entend
appel.set_deafened(true)?;  // il n'entend plus personne
```

Les deux sont séparés : un bot au casque coupé peut continuer à parler. Tant que son casque est coupé, il ne reçoit ni les voix, ni les écrans, ni les caméras. `appel.is_muted()` et `appel.is_deafened()` donnent l'état actuel.

Pour n'écouter que quand on te le demande, entre avec `ctx.join_call_deafened()`, puis rallume le casque avec `set_deafened(false)` : les personnes de l'appel sont prévenues à ce moment-là. Sans la permission « Écouter les appels », le casque reste toujours coupé.

Dix changements en 10 secondes au plus.

## <span style="color: #60A5FA;">🔷 Partager un écran</span>

```rust
appel.share_screen("film.mp4").await?;
appel.share_screen(Video::url("https://…").size(1920, 1080).fps(30).bitrate(4000)).await?;
```

Le son de la vidéo est envoyé avec l'image. `Video::screen()` partage l'écran de la machine du bot et `Video::pictures(…)` des images dessinées par ton programme. `share_screen` renvoie une valeur avec `stop()` et `finished()`.

`appel.watch_screen(id)` reçoit l'écran partagé par quelqu'un, avec la permission « Écouter les appels ». Les images arrivent encodées en VP8 ou en H.264 : à toi de les décoder.

## <span style="color: #60A5FA;">🔷 Se déplacer dans la room</span>

```rust
appel.walk_to(700.0, 850.0).await?;
appel.move_to(1300.0, 850.0)?;
appel.sit()?;
```

`walk_to` marche jusqu'à l'endroit, `move_to` y place le bot d'un coup et `sit` l'assoit sur un siège libre. Le bot contourne tout seul les meubles, les sièges et les personnes. Si la place est prise, il s'arrête juste à côté. Un nouveau déplacement annule celui en cours. En arrivant, et quand la salle change, le bot s'assoit tout seul. La room mesure environ 2 000 de large sur 1 000 de haut, avec la table au milieu ; `appel.scene().seats()` donne la place des sièges.

`appel.callers()` donne les personnes présentes avec leur position. Pour suivre quelqu'un :

```rust
if let Some((x, y)) = appel.caller(&ctx.author().id).and_then(|p| p.position) {
    appel.walk_to(x + 60.0, y).await?;
}
```

### <span style="color: #60A5FA;">🔶 Couper les collisions</span>

Pour que le bot traverse les obstacles, choisis lesquels. Le réglage dure jusqu'à la fin de l'appel et ne concerne que ton bot.

```rust
appel.set_collisions(Collisions::NONE)?; // il traverse tout
appel.set_collisions(Collisions { people: false, ..Collisions::ALL })?; // seulement les personnes
appel.set_collisions(Collisions::ALL)?; // comme au départ
```

`furniture` correspond à la table et aux objets, `seats` aux sièges et `people` aux personnes et aux autres bots.

## <span style="color: #60A5FA;">🔷 Gérer la room</span>

Le chef de la room doit d'abord autoriser le bot. Si `Permission::ManageRooms` est activée, Nookup le lui demande tout seul quand le bot rejoint l'appel : une fenêtre s'ouvre avec « Accepter » et « Refuser ». Il peut changer d'avis à tout moment dans les réglages de la room, et l'accord prend fin quand le bot quitte l'appel.

`wait_for_room` attend sa réponse, ici une minute au plus :

```rust
let appel = ctx.join_call().await?;
if !appel.wait_for_room(Duration::from_secs(60)).await? {
    ctx.reply("Le chef de la room n'a pas donné son accord.").await?;
    return Ok(());
}
```

Après un refus, la fenêtre ne se rouvre pas pour ce bot pendant une minute, même s'il quitte l'appel et revient.

| | |
| --- | --- |
| `appel.can_manage_room()` | Le bot est-il autorisé ? |
| `appel.set_scene(Scene::ExecutiveDecisions)` | Changer de salle : `Chillquarters`, `ChillquartersNight`, `ExecutiveDecisions` |
| `appel.set_proximity(true)` | Entendre les autres selon leur distance |
| `appel.set_speed(3)` | Vitesse de marche, de 0 à 5 |
| `appel.kick(&id)` | Retirer quelqu'un de l'appel |

Sans cet accord, ces fonctions renvoient `Error::NotRoomManager`.

### <span style="color: #60A5FA;">🔶 Retirer quelqu'un de l'appel</span>

```rust
bot.slash("exclure", "Retire quelqu'un de l'appel").member("qui", "La personne").run(|ctx| async move {
    if !ctx.author_is_owner().await? {
        return ctx.reply_private("Seul le propriétaire du groupe peut le faire.").await;
    }
    let Some(personne) = ctx.member("qui") else { return Ok(()) };
    ctx.join_call().await?.kick(&personne.id)?;
    ctx.reply_private(format!("{} a été retiré de l'appel.", personne.name)).await
});
```

La personne voit quel bot l'a retirée. Elle reste dans le groupe et peut revenir dans l'appel. Le chef de la room ne peut pas être retiré.

### <span style="color: #60A5FA;">🔶 L'enceinte</span>

```rust
let morceau = ctx.client.http.upload_music("ambiance.mp3").await?;
appel.speaker_play(&morceau)?;
appel.speaker_volume(0.4)?;
appel.speaker_loop(true)?;
```

L'enceinte lit les musiques de la bibliothèque du bot (`upload_music`, `music`, `delete_music`) et celles de Nookup (`speaker_play_builtin`). Il existe aussi `speaker_pause`, `speaker_resume`, `speaker_seek` et `speaker_stop`.

Pour une radio en ligne ou un autre son en direct, utilise `speaker_live` avec le nom à afficher :

```rust
let radio = appel.speaker_live("France Inter", "https://icecast.radiofrance.fr/franceinter-midfi.mp3").await?;
```

Le son sort de l'enceinte : il baisse avec la distance, et le chef de la room peut le mettre en pause ou changer son volume. Il s'arrête avec `radio.stop()`, ou quand quelqu'un met une autre musique. Un bot joue un seul son à la fois : `speaker_live` remplace ce que jouait `play`.

Au centre du disque, les membres voient l'avatar du bot. Pour y mettre une autre image, comme le logo de la radio, donne son adresse :

```rust
let radio = appel.speaker_live_with_image("France Inter", "https://exemple.fr/logo.png", "https://icecast.radiofrance.fr/franceinter-midfi.mp3").await?;
```

En Python : `appel.speaker_live(nom, son, image="https://…")`. En Node.js : `appel.speakerLive(nom, son, { image: "https://…" })`.

L'adresse commence par `https` et fait 1 000 caractères au plus. L'image est en PNG, JPEG, GIF, WebP ou AVIF, de 5 Mo au plus, carrée de préférence : elle est affichée en rond. Si elle ne se charge pas, l'avatar du bot reste.

Pendant un direct, les boutons suivant et précédent de l'enceinte préviennent le bot, qui choisit quoi mettre ensuite :

```rust
CallEvent::SpeakerSkipped { forward } => println!("{}", if forward { "suivant" } else { "précédent" }),
```

En Python et en Node.js, l'événement s'appelle `skip`, avec `forward`.

En Python, ces deux fonctions s'appellent `wait_for_room` et `speaker_live` ; en Node.js, `waitForRoom` et `speakerLive`.

### <span style="color: #60A5FA;">🔶 Sans prendre de place</span>

Un bot qui ne sert qu'à l'enceinte, comme une radio, peut entrer sans s'asseoir :

```rust
let appel = ctx.join_call_for_speaker().await?;
```

Il n'apparaît pas dans la room et n'est pas compté dans les participants. Le chef de la room l'autorise comme les autres et le retrouve dans les réglages de la room. Il faut les permissions « Rejoindre les appels » et « Gérer la room ».

En échange, il n'entend rien, ne partage pas d'écran et ne se déplace pas. Sa voix ne passe que par l'enceinte, avec `speaker_live` : `play` ne s'entend pas.

En Python : `ctx.join_call(speaker_only=True)`. En Node.js : `ctx.joinCall({ speakerOnly: true })`.

La différence avec `play` : l'enceinte est posée dans la room et tout le monde peut voir ce qu'elle joue ; `play` est la voix du bot.

## <span style="color: #60A5FA;">🔷 Suivre l'appel</span>

```rust
let mut suite = appel.events();
while let Ok(e) = suite.recv().await {
    match e {
        CallEvent::Joined(p) => println!("{} arrive", p.id),
        CallEvent::ManagerChanged(true) => { appel.set_scene(Scene::ChillquartersNight)?; }
        CallEvent::Closed => break,
        _ => {}
    }
}
```

`appel.leave().await` quitte l'appel.

---

**🚀 N'hésitez pas à nous donner votre avis sur cet article.**
