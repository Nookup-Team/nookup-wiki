# <span style="color: #60A5FA;">🔑 Connecter tes utilisateurs avec Nookup</span>

## <span style="color: #60A5FA;">🔷 1. Créer une application</span>

Crée-la depuis le menu de gauche du [portail](https://nookup.me/portal/). Dans OAuth2 :

- copie l'identifiant et le secret client ;
- déclare les adresses de retour exactes de ton site ;
- active les accès dont tu as besoin.

> Se connecter avec Nookup marche pour tout le monde et avec tous les accès, sans validation. L'utilisateur voit la liste des accès demandés et décide.

## <span style="color: #60A5FA;">🔷 2. Envoyer l'utilisateur vers Nookup</span>

Génère un `code_verifier` aléatoire (43 à 128 caractères), puis son défi : `code_challenge = base64url(SHA-256(code_verifier))`. Garde le vérificateur côté serveur. Le `state` est renvoyé tel quel : vérifie-le au retour.

```
GET https://nookup.me/portal/autoriser
  ?client_id=ID_CLIENT
  &redirect_uri=https://monsite.fr/nookup/retour
  &response_type=code
  &scope=profil connexion
  &state=VALEUR_ALEATOIRE
  &code_challenge=DEFI_PKCE
  &code_challenge_method=S256
```

L'utilisateur se connecte à Nookup si besoin, puis accepte ou refuse. Il revient sur ton adresse avec `?code=…&state=…` ou `?error=access_denied&state=…`.

## <span style="color: #60A5FA;">🔷 3. Échanger le code</span>

Depuis ton serveur, jamais depuis le navigateur. Le code vaut 60 secondes et ne sert qu'une fois.

```
POST https://nookup.me/portal/oauth/jeton
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&code=CODE
&redirect_uri=https://monsite.fr/nookup/retour
&client_id=ID_CLIENT&client_secret=SECRET
&code_verifier=VERIFICATEUR_PKCE
```

La réponse :

```json
{ "access_token": "…", "token_type": "Bearer", "expires_in": 3600,
  "refresh_token": "…", "scope": "profil connexion" }
```

## <span style="color: #60A5FA;">🔷 Renouveler ou révoquer un jeton</span>

Le jeton d'accès dure 1 heure. Renouvelle-le avec `grant_type=refresh_token&refresh_token=…`. Le jeton de renouvellement dure 30 jours et ne sert qu'une fois : le suivant est dans la réponse.

Pour révoquer un jeton : `POST /portal/oauth/revoquer` avec `token` et tes identifiants.

---

**🚀 N'hésitez pas à nous donner votre avis sur cet article.**
