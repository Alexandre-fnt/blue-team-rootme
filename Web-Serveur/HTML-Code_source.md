<img src="../Images/bannieres/web-serveur.svg" alt="Web-Serveur" width="100%">

# HTML - Code source

| Technique | Outil | Parade clé |
| :--- | :--- | :--- |
| Lecture du code source | Code source de la page | Aucune donnée sensible dans le HTML |

## Description du challenge

Ce challenge consiste à analyser le code source HTML d’une page web pour y trouver un mot de passe caché.

## Principe de la faille

Le navigateur reçoit tout le code HTML d’une page, y compris ce qu’il n’affiche pas. Une information sensible laissée dans ce code est donc envoyée à chaque visiteur.

## Indice

Ce que tu vois à l’écran n’est qu’une partie de ce que le serveur t’a envoyé.

## Ce que j'ai appris

Ce qui n’est pas affiché n’est pas caché pour autant.

## Ma démarche

<details>
<summary><b>⚠ Spoiler : voir ma démarche</b></summary>

<br>

L’emplacement du mot de passe est remplacé par `[masqué]`.

1. **Accès au code :** j’ai ouvert le code source de la page (`Ctrl + U`) et l’outil d’inspection (`F12`).
2. **Recherche des zones sensibles :** j’ai passé en revue les endroits où une information peut traîner, comme les balises `<input>`, `<script>` ou `<meta>`.
3. **Résultat :** le mot de passe était écrit en clair dans `[masqué]`.

</details>

## Analyse Blue Team

### <img src="../Images/icones/detection.svg" height="20" alt=""> Détection

- Effectuer des scans automatiques du code source avec des outils comme Burp Suite ou ZAP.
- Surveiller les logs d'accès pour détecter des comportements suspects (ex : ouverture répétée du code source).

### <img src="../Images/icones/prevention.svg" height="20" alt=""> Prévention

> [!IMPORTANT]
> Ne jamais stocker d'informations sensibles en clair dans le HTML.

- Supprimer les informations sensibles du code avant la mise en production.

### <img src="../Images/icones/reaction.svg" height="20" alt=""> Réaction

- Retirer immédiatement le mot de passe exposé et forcer une mise à jour.
- Notifier les administrateurs système et imposer un changement de mot de passe.
- Effectuer un audit de sécurité pour éviter que ce type d’erreur ne se reproduise.

---

[← JavaScript - Source](../Web-Client/Javascript%20-%20Source.md) · [Sommaire](../README.md) · [HTTP - Directory indexing →](../Web-Serveur/HTTP-Directory%20indexing.md)
