# <span style="color: #60A5FA;">🔔 Recevoir les webhooks</span>

Chaque message est un POST en JSON :

```json
{ "evenement": "autorisation.retiree", "application": "ID_CLIENT",
  "utilisateur": "8", "date": 1766300000000 }
```

## <span style="color: #60A5FA;">🔷 Vérifier la signature</span>

Le message porte l'en-tête `X-Nookup-Signature: t=1700000000,v1=…`.

1. Calcule `HMAC-SHA256(secret, t + "." + corps_brut)` en hexadécimal.
2. Compare le résultat avec `v1`.
3. Refuse le message si `t` a plus de 5 minutes.

---

**🚀 N'hésitez pas à nous donner votre avis sur cet article.**
