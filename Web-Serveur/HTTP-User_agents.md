<img src="../Images/bannieres/web-serveur.svg" alt="Web-Serveur" width="100%">

# HTTP - User-Agent

| Technique | Outil | Parade clé |
| :--- | :--- | :--- |
| Usurpation du User-Agent | Requête HTTP modifiée | Authentification robuste |

## Description du challenge

Ce challenge consiste à contourner une restriction basée sur l'User-Agent du navigateur.

## Principe de la faille

Le User-Agent est une simple information envoyée par le navigateur pour se présenter. Si l’application s’en sert pour décider qui a accès à une page, il suffit de se présenter autrement.

## Indice

Ton navigateur se présente à chaque visite. Est-il obligé de dire la vérité ?

## Ce que j'ai appris

Le User-Agent décrit un navigateur, il n’authentifie personne.

## Ma démarche

<details>
<summary><b>⚠ Spoiler : voir ma démarche</b></summary>

<br>

La valeur utilisée est remplacée par `[masqué]`.

1. **Observation :** l’application refuse l’accès si le User-Agent ne correspond pas à celui qu’elle attend.
2. **Modification de la requête :** j’ai envoyé une requête HTTP vers l’URL cible avec le User-Agent `[masqué]`.
3. **Analyse de la réponse :** le serveur m’a accepté et a renvoyé une page contenant un mot de passe.

<p align="center">
  <img src="../Images/http-user-agent-flou.png" alt="Réponse du serveur, mot de passe flouté" width="70%">
</p>

<p align="center">
  <sub>Le mot de passe a été flouté pour éviter la divulgation de la réponse.</sub>
</p>

</details>

## Analyse Blue Team

### <img src="../Images/icones/detection.svg" height="20" alt=""> Détection

- Surveiller les requêtes avec des User-Agents inhabituels dans les logs du serveur.
- Comparer les User-Agents utilisés avec ceux d’une liste blanche autorisée.

### <img src="../Images/icones/prevention.svg" height="20" alt=""> Prévention

> [!IMPORTANT]
> Ne pas se baser uniquement sur l’User-Agent pour l’authentification

- Implémenter des mécanismes d’authentification robustes et complémentaires.

### <img src="../Images/icones/reaction.svg" height="20" alt=""> Réaction

- Bloquer les User-Agents suspects et alerter la sécurité.
- Ajouter des mécanismes de vérification multi-facteurs pour les accès sensibles.

---

[← HTTP - Filtrage IP](../Web-Serveur/HTTP-Filtrage_IP.md) · [Sommaire](../README.md) · [PHP - Injection de commande →](../Web-Serveur/PHP-Injection_de_commande.md)
