<img src="../Images/bannieres/web-serveur.svg" alt="Web-Serveur" width="100%">

# HTTP - User-Agent

| Technique | Outil | Parade clé |
| :--- | :--- | :--- |
| Usurpation du User-Agent | Requête HTTP modifiée | Authentification robuste |

## Description du challenge

Ce challenge consiste à contourner une restriction basée sur l'User-Agent du navigateur.

## Méthode d'attaque

L'application refuse l'accès si le User-Agent ne correspond pas à celui d'un administrateur. En modifiant ce dernier, nous obtenons une réponse contenant un mot de passe.

### Pseudo-code de l'attaque

```plaintext
1. Effectuer une requête HTTP vers l’URL cible.
2. Spécifier un User-Agent particulier (ex. "admin").
3. Récupérer et analyser la réponse du serveur.
4. Identifier toute information sensible retournée.
```

<p align="center">
  <img src="../Images/http-user-agent-flou.png" alt="Réponse du serveur, mot de passe flouté" width="70%">
</p>

<p align="center">
  <sub>Le mot de passe a été flouté pour éviter la divulgation de la réponse.</sub>
</p>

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
- Ajouter des mécanismes de vérification multi-facteurs pour l’accès admin.

---

[← HTTP - Filtrage IP](../Web-Serveur/HTTP-Filtrage_IP.md) · [Sommaire](../README.md) · [PHP - Injection de commande →](../Web-Serveur/PHP-Injection_de_commande.md)
