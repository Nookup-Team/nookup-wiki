# <span style="color: #60A5FA;">🟩 Le module Node.js</span>

Le module `nookup` existe aussi pour Node.js, à partir de la version 22.12, en JavaScript ou en TypeScript. Il fait les mêmes choses que le [module Rust](bots-module.md) : choisis le langage que tu connais. Son code et trois exemples sont sur [GitHub](https://github.com/Nookup-Team/nookup-js).

## <span style="color: #60A5FA;">🔷 Préparer le projet</span>

Crée d'abord ton bot dans le portail, comme expliqué dans [Créer un bot](bots.md), puis, dans un dossier vide :

```
npm init -y
npm pkg set type=module
npm install nookup
```

Crée un fichier `.env` dans le même dossier :

```
NOOKUP_TOKEN=nkb_ton_jeton
```

Si tu utilises Git, ajoute `.env` et `node_modules` à ton `.gitignore`.

## <span style="color: #60A5FA;">🔷 Le premier bot</span>

Dans `bot.js` :

```js
import { Bot, Permission } from "nookup";

const bot = Bot.fromEnv();
bot.permissions(Permission.SendMessages);

bot.command("ping", async (ctx) => {
  await ctx.reply("Pong !");
});

bot.slash("bonjour", "Dit bonjour", async (ctx) => {
  await ctx.reply(`Bonjour ${ctx.author.name} !`);
});

bot.run();
```

Lance-le avec `node bot.js`. La console affiche `[nookup] Connected as …`.

Mets `await` devant chaque appel à Nookup. Dans un programme plus grand, remplace `bot.run()` par `await bot.start()`, et arrête le bot avec `bot.stop()`.

## <span style="color: #60A5FA;">🔷 Répondre à un message</span>

| Fonction | Effet |
| --- | --- |
| `ctx.reply("texte")` | Répondre au message |
| `ctx.send("texte")` | Écrire dans le groupe |
| `ctx.edit(id, "texte")` | Modifier un message du bot |
| `ctx.delete(id)` | Supprimer un message du bot, ou de quelqu'un d'autre avec l'accord du propriétaire du groupe |
| `ctx.deleteMessage()` | Supprimer le message reçu, avec le même accord |
| `ctx.react("👍")` | Réagir au message |
| `ctx.typing()` | Montrer que le bot écrit |
| `ctx.members()` | Les membres du groupe |
| `ctx.removeMember(personne)` | Expulser quelqu'un, avec `Permission.RemoveMembers` et l'accord du propriétaire du groupe |
| `ctx.banMember(personne, 7 * 86400)` | Bannir quelqu'un, avec `Permission.BanMembers` et le même accord. La durée est en secondes. Sans elle, il n'y a pas de limite |
| `ctx.unbanMember(personne)` | Débannir |
| `ctx.bans()` | Les personnes bannies |
| `ctx.muteMember(personne, 600)` | Rendre muet, avec `Permission.MuteMembers` et le même accord |
| `ctx.unmuteMember(personne)` | Rendre la parole |
| `ctx.joinCall({ deafened: true })` | Rejoindre l'appel casque coupé. Ensuite : `appel.setDeafened(false)` et `appel.setMuted(true)` |
| `ctx.joinCall({ speakerOnly: true })` | Rejoindre l'appel seulement pour l'enceinte, sans place dans la room |
| `ctx.authorIsOwner()` | L'auteur est-il le propriétaire du groupe ? |
| `ctx.authorIsAdmin()` | L'auteur est-il administrateur ou propriétaire du groupe ? |

`ctx.rest` contient ce qui suit la commande, et `ctx.args` la même chose découpée à chaque espace. `ctx.client.http` donne accès à toute l'[API](bots-api.md).

## <span style="color: #60A5FA;">🔷 Commandes /</span>

```js
import { Option } from "nookup";

const options = [Option.text("titre", "Titre ou lien"), Option.integer("volume", "De 0 à 100", { required: false })];

bot.slash("jouer", "Joue un titre", options, async (ctx) => {
  await ctx.reply(`Je joue ${ctx.text("titre")}`);
});
```

Les options sont `text`, `integer`, `number`, `boolean`, `member` et `choice`. Mets les obligatoires en premier. `ctx.replyPrivate("texte")` répond seulement à la personne.

## <span style="color: #60A5FA;">🔷 Fichiers, sondages et embeds</span>

```js
import { Embed, File, NewPoll } from "nookup";

await ctx.reply("Regarde", { files: ["chat.mp4", new File("notes.txt", "Du texte")] });
await ctx.send(new NewPoll("On joue ce soir ?", ["Oui", "Non"], { duration: NewPoll.OneHour }));
await ctx.send(new Embed({ title: "Soirée", description: "Tout le monde est **invité**.", color: 0x6C00FF }).field("Heure", "20 h", { inline: true }));
```

## <span style="color: #60A5FA;">🔷 Boutons et fenêtres</span>

```js
import { Button, Field, Modal } from "nookup";

bot.command("avis", async (ctx) => {
  await ctx.reply("Ton avis ?", { buttons: [new Button("avis:12", "Donner mon avis")] });
});

bot.button("avis", async (ctx) => {
  const champs = [Field.integer("note", "Note sur 5"), Field.longText("texte", "Pourquoi ?", { required: false })];
  await ctx.openModal(new Modal(`avis:${ctx.arg}`, "Ton avis", champs));
});

bot.modal("avis", async (ctx) => {
  await ctx.reply(`${ctx.integer("note")} sur 5. ${ctx.text("texte")}`);
});
```

Ce qui suit `:` dans l'identifiant est à toi : tu le retrouves dans `ctx.arg`.

## <span style="color: #60A5FA;">🔷 Messages privés et événements</span>

```js
bot.onMessage(async (ctx) => {
  if (ctx.message.mentionsMe) await ctx.reply("Oui ?");
});

bot.onDirectMessage(async (dm) => {
  await dm.reply(`Tu as écrit : ${dm.message.text}`);
});

bot.event("member.join", async (client, event) => {
  const noms = event.members.map((m) => m.name).join(", ");
  await client.group(event.groupId).send(`Bienvenue ${noms} !`);
});
```

`bot.onEvent` reçoit tous les événements. Leur liste est dans [L'API des bots](bots-api.md).

## <span style="color: #60A5FA;">🔷 Appels</span>

Il faut [ffmpeg](https://ffmpeg.org/download.html) sur la machine du bot.

```js
import { Audio } from "nookup";

bot.command("musique", async (ctx) => {
  const appel = await ctx.joinCall();
  const son = await appel.play(Audio.url(ctx.rest));
  son.setVolume(0.5);
  await son.finished();
});
```

| Fonction | Effet |
| --- | --- |
| `await appel.play("son.mp3")` | Diffuser un son. Le résultat a `pause`, `resume`, `stop` et `setVolume` |
| `await appel.shareScreen("film.mp4")` | Partager un écran |
| `for await (const voix of appel.listen())` | Écouter, avec un bot vérifié. `listen({ nearby: true })` tient compte de la distance |
| `await appel.walkTo(700, 850)` | Marcher dans la room |
| `appel.setScene(Scene.ExecutiveDecisions)` | Changer de salle, si le chef de la room l'autorise |
| `await appel.leave()` | Quitter l'appel |

Les permissions et les règles sont celles d'[Appels et rooms](bots-appels.md). Quand le lien vient d'un utilisateur, utilise toujours `Audio.url` : il refuse les fichiers de ta machine.

## <span style="color: #60A5FA;">🔷 Erreurs</span>

Toutes les erreurs du module sont des `NookupError`. `erreur.code` donne le code de l'API, ou `null`.

```js
import { NookupError } from "nookup";

try {
  const appel = await ctx.joinCall();
} catch (erreur) {
  if (erreur instanceof NookupError && erreur.code === "no_active_call") await ctx.reply("Lance d'abord un appel.");
  else throw erreur;
}
```

La liste des codes est dans [Codes d'erreur](bots-erreurs.md).

---

**🚀 N'hésitez pas à nous donner votre avis sur cet article.**
