# Contribuer 🤲

Découvrez comment **contribuer** à la documentation de **nookup** ! La contribution est totallement **libre**, mais attention, chaque modification est **verifiée** !

## Pré-Requis 📋

* Posséder un compte GitHub : [Inscription GitHub](https://github.com/join).
* Posséder GIT sur votre pc : [Télécharger Git](https://git-scm.com/downloads).
* Posséder un éditeur de code comme [Visual Studio Code](https://code.visualstudio.com/).

## Installer et configurer Git ⚙️

Après l'installation, ouvrez votre terminal et **configurez** votre nom et email (ceux utilisés pour GitHub) :

```bash
git config --global user.name "Votre Nom"
git config --global user.email "votre-email@example.com"
```

## Contribuer 🚀

### 🔷 1. Forker le repository

* Rendez-vous sur [nookup-wiki](https://github.com/LeLe14-Dev/nookup-wiki)
* Cliquez sur le bouton **"Fork"** en haut à droite pour créer une **copie du repository** sur votre compte.

### 🔷 2. Cloner votre fork sur votre PC

Copiez le lien de votre fork puis dans votre terminal :

```bash
git clone https://github.com/VOTRE-NOM-UTILISATEUR/nookup-wiki.git
cd nookup-wiki
```

### 🔷 3. Créer une nouvelle branche

Créez une **branche par sujet** traité pour bien organiser vos contributions :

```bash
git checkout -b nom-de-votre-branche
```

Exemple : `git checkout -b correction-ortographe`

### 🔷 4. Modifier le wiki

* Utilisez Visual Studio Code pour **éditer** les fichiers markdown (`.md`).
* Vous pouvez également **créer de nouveaux fichiers**, par exemple `utilisé-les-groupes.md`.

Exemple de structure markdown simple :

```markdown
# Titre principal

## Sous-titre

Votre contenu ici...

- Liste à puces
- Second point

[Un lien utile](http://example.com)
```

### 🔷 5. Ajouter vos modifications à GIT

Dans votre terminal, **ajoutez** et **validez** vos changements :

```bash
git add .
git commit -m "Correction d'une faute dans 'friends.md'"
```

### 🔷 6. Envoyer votre contribution

Envoyez vos **modifications** sur GitHub :

```bash
git push origin nom-de-votre-branche
```

### 🔷 7. Ouvrir une Pull Request (PR)

* Retournez sur **votre fork** du projet GitHub.
* Cliquez sur **"Compare & pull request"**.
* Décrivez votre contribution **clairement** puis validez en cliquant sur **"Create pull request"**.

## 💡 Bonnes pratiques et conseil

* Restez **clair** et concis dans vos explications.
* Vérifiez **l'orthographe** et la **grammaire**.
* **Structurez** bien vos pages markdown.
* Utilisez les **prévisualisations** markdown de Visual Studio Code **(Ctrl + Shift + V)** avant de soumettre.

## 🛠️ En cas de problème

N'hésitez pas à créer une [issue](https://github.com/LeLe14-Dev/nookup-wiki/issues) sur GitHub pour demander de l'aide ou poser une question.

Merci pour votre contribution ! ✨