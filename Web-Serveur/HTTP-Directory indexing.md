<img src="../Images/bannieres/web-serveur.svg" alt="Web-Serveur" width="100%">

# HTTP - Directory indexing

| Technique | Outil | Parade clé |
| :--- | :--- | :--- |
| Exploration d’un index de répertoire | Navigateur | Désactiver l’indexation |

## Description du challenge

Ce challenge repose sur la mauvaise configuration d’un serveur HTTP laissant visible l’arborescence de ses répertoires. L’objectif est de retrouver un fichier contenant le flag.

## Principe de la faille

Quand un dossier n’a pas de page d’index et que le serveur autorise le listing, il affiche tous ses fichiers. Un attaquant peut alors parcourir l’arborescence et tomber sur des sauvegardes ou des fichiers oubliés.

## Indice

Une page qui semble vide ne l’est pas toujours dans son code. Et une URL peut se lire dossier par dossier.

## Ce que j'ai appris

Ne pas créer de lien vers un fichier ne suffit pas à le protéger.

## Ma démarche

<details>
<summary><b>⚠ Spoiler : voir ma démarche</b></summary>

<br>

Les chemins et les noms de fichiers sont remplacés par `[masqué]`.

1. **Page principale vide :** aucun champ ou contenu utile visible.
2. **Inspection du code source :** j’y ai repéré une référence à un fichier, `[masqué]`, qui laissait penser à un chemin relatif vers une ressource.
3. **Fausse piste :** en accédant directement à ce fichier, je suis tombé sur une page troll.
4. **Remontée d’un niveau dans l’arborescence :** au lieu de m’arrêter là, j’ai ouvert le dossier parent. Le serveur a renvoyé une **vue d’index de répertoire**, avec les noms, tailles et dates des fichiers.
5. **Exploration manuelle :** l’index montrait aussi un sous-dossier `[masqué]`, qui contenait le fichier recherché.

</details>

## Analyse Blue Team

### <img src="../Images/icones/detection.svg" height="20" alt=""> Détection

- Surveillance des requêtes HTTP vers des chemins non documentés (administration, sauvegardes...).
- Alertes sur les accès à des ressources sensibles ou peu communes.

### <img src="../Images/icones/prevention.svg" height="20" alt=""> Prévention

> [!IMPORTANT]
> Désactiver l’indexation de répertoire dans la configuration du serveur web (Apache, Nginx...).

- Placer un fichier `index.html` vide dans les répertoires pour éviter l'affichage de leur contenu.
- Restreindre l'accès aux répertoires sensibles par authentification ou filtrage IP.

### <img src="../Images/icones/reaction.svg" height="20" alt=""> Réaction

- Auditer les fichiers exposés publiquement pour détecter d’éventuelles fuites.
- Supprimer les fichiers inutiles en production (ex : anciens fichiers de dev, sauvegardes).
- Mettre à jour la configuration du serveur pour bloquer l’accès aux chemins sensibles.

---

[← HTML - Code source](../Web-Serveur/HTML-Code_source.md) · [Sommaire](../README.md) · [HTTP - Filtrage IP →](../Web-Serveur/HTTP-Filtrage_IP.md)
