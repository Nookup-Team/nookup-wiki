# <span style="color: #60A5FA;">🐍 Le module Python</span>

Le module `nookup` existe aussi pour Python, à partir de la version 3.10. Il fait les mêmes choses que le [module Rust](bots-module.md) : choisis le langage que tu connais. Son code et trois exemples sont sur [GitHub](https://github.com/Nookup-Team/nookup-py).

## <span style="color: #60A5FA;">🔷 Préparer le projet</span>

Crée d'abord ton bot dans le portail, comme expliqué dans [Créer un bot](bots.md), puis :

```
python -m venv .venv
source .venv/bin/activate
pip install nookup
```

Sous Windows, la deuxième ligne est `.venv\Scripts\activate`.

Crée un fichier `.env` dans le même dossier :

```
NOOKUP_TOKEN=nkb_ton_jeton
```

Si tu utilises Git, ajoute `.env` et `.venv` à ton `.gitignore`.

## <span style="color: #60A5FA;">🔷 Le premier bot</span>

Dans `bot.py` :

```python
from nookup import Bot, Permission

bot = Bot.from_env()
bot.permissions(Permission.SEND_MESSAGES)


@bot.command("ping")
async def ping(ctx):
    await ctx.reply("Pong !")


@bot.slash("bonjour", "Dit bonjour")
async def bonjour(ctx):
    await ctx.reply(f"Bonjour {ctx.author.name} !")


bot.run()
```

Lance-le avec `python bot.py`. La console affiche `[nookup] Connected as …`.

Chaque fonction s'écrit avec `async def`, et chaque appel à Nookup avec `await`. Dans un programme qui utilise déjà asyncio, remplace `bot.run()` par `await bot.start()`.

## <span style="color: #60A5FA;">🔷 Répondre à un message</span>

| Fonction | Effet |
| --- | --- |
| `ctx.reply("texte")` | Répondre au message |
| `ctx.send("texte")` | Écrire dans le groupe |
| `ctx.edit(id, "texte")` | Modifier un message du bot |
| `ctx.delete(id)` | Supprimer un message du bot, ou de quelqu'un d'autre avec l'accord du propriétaire du groupe |
| `ctx.delete_message()` | Supprimer le message reçu, avec le même accord |
| `ctx.react("👍")` | Réagir au message |
| `ctx.typing()` | Montrer que le bot écrit |
| `ctx.members()` | Les membres du groupe |
| `ctx.remove_member(personne)` | Expulser quelqu'un, avec `Permission.REMOVE_MEMBERS` et l'accord du propriétaire du groupe |
| `ctx.ban_member(personne, timedelta(days=7))` | Bannir quelqu'un, avec `Permission.BAN_MEMBERS` et le même accord. La durée peut aussi être en secondes. Sans elle, il n'y a pas de limite |
| `ctx.unban_member(personne)` | Débannir |
| `ctx.bans()` | Les personnes bannies |
| `ctx.mute_member(personne, 600)` | Rendre muet, avec `Permission.MUTE_MEMBERS` et le même accord |
| `ctx.unmute_member(personne)` | Rendre la parole |
| `ctx.join_call(deafened=True)` | Rejoindre l'appel casque coupé. Ensuite : `appel.set_deafened(False)` et `appel.set_muted(True)` |
| `ctx.join_call(speaker_only=True)` | Rejoindre l'appel seulement pour l'enceinte, sans place dans la room |
| `ctx.author_is_owner()` | L'auteur est-il le propriétaire du groupe ? |
| `ctx.author_is_admin()` | L'auteur est-il administrateur ou propriétaire du groupe ? |

Bannir et rendre muet demandent le module 0.3.0 ou plus récent : lance `pip install -U nookup` si besoin.

`ctx.rest` contient ce qui suit la commande, et `ctx.args` la même chose découpée à chaque espace. `ctx.client.http` donne accès à toute l'[API](bots-api.md).

## <span style="color: #60A5FA;">🔷 Commandes /</span>

```python
from nookup import Option


@bot.slash("jouer", "Joue un titre", Option.text("titre", "Titre ou lien"), Option.integer("volume", "De 0 à 100", required=False))
async def jouer(ctx):
    await ctx.reply(f"Je joue {ctx.text('titre')}")
```

Les options sont `text`, `integer`, `number`, `boolean`, `member` et `choice`. Mets les obligatoires en premier. `ctx.reply_private("texte")` répond seulement à la personne.

## <span style="color: #60A5FA;">🔷 Fichiers, sondages et embeds</span>

```python
from nookup import Embed, File, NewPoll

await ctx.reply("Regarde", files=["chat.mp4", File("notes.txt", "Du texte")])
await ctx.send(NewPoll("On joue ce soir ?", ["Oui", "Non"], duration=NewPoll.ONE_HOUR))
await ctx.send(Embed(title="Soirée", description="Tout le monde est **invité**.", color=0x6C00FF).field("Heure", "20 h", inline=True))
```

## <span style="color: #60A5FA;">🔷 Boutons et fenêtres</span>

```python
from nookup import Button, Field, Modal


@bot.command("avis")
async def avis(ctx):
    await ctx.reply("Ton avis ?", buttons=[Button("avis:12", "Donner mon avis")])


@bot.button("avis")
async def ouvrir(ctx):
    await ctx.open_modal(Modal(f"avis:{ctx.arg}", "Ton avis", Field.integer("note", "Note sur 5"), Field.long_text("texte", "Pourquoi ?", required=False)))


@bot.modal("avis")
async def recu(ctx):
    await ctx.reply(f"{ctx.integer('note')} sur 5. {ctx.text('texte')}")
```

Ce qui suit `:` dans l'identifiant est à toi : tu le retrouves dans `ctx.arg`.

## <span style="color: #60A5FA;">🔷 Messages privés et événements</span>

```python
@bot.on_message
async def message(ctx):
    if ctx.message.mentions_me:
        await ctx.reply("Oui ?")


@bot.on_direct_message
async def prive(dm):
    await dm.reply(f"Tu as écrit : {dm.message.text}")


@bot.event("member.join")
async def arrivee(client, event):
    noms = ", ".join(m.name for m in event.members)
    await client.group(event.group_id).send(f"Bienvenue {noms} !")
```

`bot.on_event` reçoit tous les événements. Leur liste est dans [L'API des bots](bots-api.md).

## <span style="color: #60A5FA;">🔷 Appels</span>

Il faut [ffmpeg](https://ffmpeg.org/download.html) et deux modules de plus :

```
pip install "nookup[calls]"
```

```python
from nookup import Audio


@bot.command("musique")
async def musique(ctx):
    appel = await ctx.join_call()
    son = await appel.play(Audio.url(ctx.rest))
    son.set_volume(0.5)
    await son.finished()
```

| Fonction | Effet |
| --- | --- |
| `await appel.play("son.mp3")` | Diffuser un son. Le résultat a `pause`, `resume`, `stop` et `set_volume` |
| `await appel.share_screen("film.mp4")` | Partager un écran |
| `async for voix in appel.listen():` | Écouter, avec un bot vérifié. `listen(nearby=True)` tient compte de la distance |
| `await appel.walk_to(700, 850)` | Marcher dans la room |
| `appel.set_scene(Scene.EXECUTIVE_DECISIONS)` | Changer de salle, si le chef de la room l'autorise |
| `await appel.leave()` | Quitter l'appel |

Les permissions et les règles sont celles d'[Appels et rooms](bots-appels.md). Quand le lien vient d'un utilisateur, utilise toujours `Audio.url` : il refuse les fichiers de ta machine.

## <span style="color: #60A5FA;">🔷 Erreurs</span>

Toutes les erreurs du module sont des `NookupError`. `erreur.code` donne le code de l'API, ou `None`.

```python
from nookup import NookupError

try:
    appel = await ctx.join_call()
except NookupError as erreur:
    if erreur.code == "no_active_call":
        await ctx.reply("Lance d'abord un appel.")
    else:
        raise
```

La liste des codes est dans [Codes d'erreur](bots-erreurs.md).

---

**🚀 N'hésitez pas à nous donner votre avis sur cet article.**
