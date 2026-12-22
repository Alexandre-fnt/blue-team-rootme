<img src="../Images/bannieres/web-serveur.svg" alt="Web-Serveur" width="100%">

# HTML - Code source

| Technique | Outil | Parade clé |
| :--- | :--- | :--- |
| Mot de passe laissé dans le HTML | Code source de la page | Aucune donnée sensible dans le HTML |

## Description du challenge

Ce challenge consiste à analyser le code source HTML d’une page web pour y trouver un mot de passe caché.

## Méthode d'attaque

1. **Accéder à la page web** et ouvrir l'outil d'inspection (`Ctrl + U` ou `F12 > Inspecter l'élément`).
2. **Chercher les champs sensibles** : analyser les balises `<input>`, `<script>`, `<meta>`, etc.
3. **Trouver le mot de passe** dans un commentaire, un script JavaScript ou une variable en clair.

## Analyse Blue Team

### <img src="../Images/icones/detection.svg" height="20" alt=""> Détection

- Effectuer des scans automatiques du code source avec des outils comme Burp Suite ou ZAP.
- Surveiller les logs d'accès pour détecter des comportements suspects (ex : ouverture répétée du code source).

### <img src="../Images/icones/prevention.svg" height="20" alt=""> Prévention

> [!IMPORTANT]
> Ne jamais stocker d'informations sensibles en clair dans le HTML.

- Supprimer les commentaires contenant des mots de passe avant la mise en production.

### <img src="../Images/icones/reaction.svg" height="20" alt=""> Réaction

- Retirer immédiatement le mot de passe exposé et forcer une mise à jour.
- Notifier les administrateurs système et imposer un changement de mot de passe.
- Effectuer un audit de sécurité pour éviter que ce type d’erreur ne se reproduise.

---

[← JavaScript - Source](../Web-Client/Javascript%20-%20Source.md) · [Sommaire](../README.md) · [HTTP - Directory indexing →](../Web-Serveur/HTTP-Directory%20indexing.md)
