<img src="../Images/bannieres/web-client.svg" alt="Web-Client" width="100%">

# JavaScript - Source

| Technique | Outil | Parade clé |
| :--- | :--- | :--- |
| Analyse du code JavaScript | Code source de la page | Authentification côté serveur |

## Description du challenge

Ce challenge propose une page web qui demande un mot de passe via une fenêtre pop-up JavaScript.

## Principe de la faille

Le script qui vérifie le mot de passe s’exécute chez le visiteur. Son code est donc lisible, avec tout ce qu’il contient.

## Indice

Avant de chercher le mot de passe, cherche ce qui le vérifie.

## Ce que j'ai appris

Tout ce qui est écrit dans un script côté client doit être considéré comme public.

## Ma démarche

<details>
<summary><b>⚠ Spoiler : voir ma démarche</b></summary>

<br>

Le nom de la fonction et la condition de vérification sont remplacés par `[masqué]`.

1. **Lancement du challenge :** une fenêtre pop-up s’affiche pour entrer un mot de passe.
2. **Comportement :** avec un mot de passe incorrect, la page semble vide.
3. **Inspection de la page :** dans le code source, j’ai trouvé la fonction de vérification, `[masqué]`, définie directement dans le JavaScript. Le mot de passe attendu y apparaît dans `[masqué]`.
4. **Validation :** j’ai relancé la page et saisi ce mot de passe dans la pop-up.

</details>

## Analyse Blue Team

### <img src="../Images/icones/detection.svg" height="20" alt=""> Détection

- Inspecter les journaux d'accès HTTP pour repérer des accès récurrents à la page en question sans authentification correcte.
- Requêtes JavaScript ou appels aux fonctions côté client peuvent être suivis par un WAF ou un reverse proxy.

### <img src="../Images/icones/prevention.svg" height="20" alt=""> Prévention

> [!IMPORTANT]
> Ne jamais stocker de mot de passe en clair dans le code client (JavaScript).

- Utiliser une authentification côté serveur (via une API ou des sessions).
- Obfusquer le code JavaScript (même si ce n'est pas une vraie protection, ça retarde les attaques).

### <img src="../Images/icones/reaction.svg" height="20" alt=""> Réaction

- Dépublier la page ou modifier le challenge si elle est exposée publiquement.
- Informer les développeurs des risques de logique côté client non sécurisée.
- Mettre en place des processus de revue de code pour vérifier ce type de faille avant mise en production.

---

[← JavaScript - Obfuscation](../Web-Client/Javascript%20-%20Obfuscation.md) · [Sommaire](../README.md) · [HTML - Code source →](../Web-Serveur/HTML-Code_source.md)
