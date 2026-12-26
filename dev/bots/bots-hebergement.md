# <span style="color: #60A5FA;">🖥️ Héberger un bot</span>

Ton bot marche tant que son programme est lancé. Pour qu'il réponde jour et nuit, mets-le sur une machine toujours allumée. Il n'a besoin d'aucun port ouvert ni de nom de domaine.

Un bot ne peut tourner qu'à un seul endroit à la fois : lancé une deuxième fois avec le même jeton, le premier s'arrête.

## <span style="color: #60A5FA;">🔷 Pterodactyl</span>

1. Télécharge l'egg de ton langage : [Rust](https://nookup.me/portal/eggs/egg-nookup-bot.json), [Python](https://nookup.me/portal/eggs/egg-nookup-bot-python.json) ou [Node.js](https://nookup.me/portal/eggs/egg-nookup-bot-node.json).
2. Dans l'administration du panel, ouvre « Nests », puis « Import Egg ».
3. Crée un serveur avec cet egg : 1,5 Go de mémoire et 3 Go de disque au minimum en Rust, 256 Mo et 1 Go en Python ou en Node.js.
4. Dans l'onglet « Startup » du serveur, colle le jeton dans « Bot token ».

## <span style="color: #60A5FA;">🔷 Pelican</span>

Les eggs sont au format de Pelican : [Rust](https://nookup.me/portal/eggs/egg-nookup-bot.yaml), [Python](https://nookup.me/portal/eggs/egg-nookup-bot-python.yaml) ou [Node.js](https://nookup.me/portal/eggs/egg-nookup-bot-node.yaml). Importe le tien depuis la page « Eggs » de l'administration.

## <span style="color: #60A5FA;">🔷 Réglages de l'egg</span>

| Réglage | Rôle |
| --- | --- |
| Bot token | Le jeton du portail |
| Bot file | Python et Node.js : le fichier qui lance le bot, `bot.py` ou `bot.js` par défaut |
| Git repository | L'adresse HTTPS du dépôt de ton bot. Vide : un petit bot d'exemple est créé |
| Git branch | La branche à utiliser |
| Update at startup | `1` pour prendre la dernière version du dépôt à chaque démarrage |
| Git username, Git access token | Pour un dépôt privé. Un jeton en lecture seule suffit |

En Rust, le premier démarrage compile le bot et prend quelques minutes. Les suivants sont rapides. En Python, les modules écrits dans `requirements.txt` sont installés à chaque démarrage : mets-y au moins `nookup`, ou `nookup[calls]` pour les appels. En Node.js, ce sont ceux de `package.json`. Le panel affiche le serveur comme démarré à la ligne `[nookup] Connected as …`.

> Toute personne qui a accès au serveur dans le panel peut lire le jeton. Ne partage cet accès qu'avec des personnes de confiance.

## <span style="color: #60A5FA;">🔷 VPS Linux</span>

En Python, remplace `ExecStart` par `/opt/mon-bot/.venv/bin/python -u bot.py`. En Node.js, mets `/usr/bin/node bot.js`. En Rust, compile le bot avec `cargo build --release`, copie `target/release/mon-bot` dans `/opt/mon-bot`, puis crée `/etc/systemd/system/mon-bot.service` :

```
[Unit]
Description=Mon bot Nookup
Wants=network-online.target
After=network-online.target

[Service]
User=mon-bot
WorkingDirectory=/opt/mon-bot
EnvironmentFile=/opt/mon-bot/.env
ExecStart=/opt/mon-bot/mon-bot
Restart=on-failure
RestartSec=30

[Install]
WantedBy=multi-user.target
```

Mets `NOOKUP_TOKEN=…` dans `/opt/mon-bot/.env`, puis :

```
sudo useradd --system mon-bot
sudo chown -R mon-bot /opt/mon-bot
sudo chmod 600 /opt/mon-bot/.env
sudo systemctl enable --now mon-bot
```

`journalctl -u mon-bot -f` affiche ce que le bot écrit.

---

**🚀 N'hésitez pas à nous donner votre avis sur cet article.**
