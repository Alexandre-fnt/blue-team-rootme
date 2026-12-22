<img src="../Images/bannieres/web-client.svg" alt="Web-Client" width="100%">

# JavaScript - Obfuscation

| Technique | Outil | Parade clé |
| :--- | :--- | :--- |
| Décodage d’une chaîne obfusquée | Outil de décodage | Aucun secret côté client |

## Description du challenge

Ce challenge propose une page web qui affiche une pop-up demandant un mot de passe.

## Principe de la faille

Le mot de passe est vérifié dans le navigateur. Même encodé, il est donc envoyé à chaque visiteur, et un encodage s’inverse sans clé.

## Indice

Si ton navigateur peut vérifier le mot de passe, où se trouve-t-il ?

## Ce que j'ai appris

Encoder n’est pas chiffrer : un secret n’a rien à faire côté client.

## Ma démarche

<details>
<summary><b>⚠ Spoiler : voir ma démarche</b></summary>

<br>

Le nom de la variable, la chaîne et l’encodage utilisé sont remplacés par `[masqué]`.

1. **Lancement du challenge :** une fenêtre `prompt()` apparaît pour entrer le mot de passe.
2. **Affichage du code source :** clic droit > « Afficher le code source de la page ».
3. **Observation :** dans la balise `<script>`, j’ai repéré une variable contenant une chaîne illisible, `[masqué]`.
4. **Analyse :** la forme de la chaîne m’a fait penser à un encodage connu, `[masqué]`. Le script la décode lui-même avant de la comparer à la saisie, ce qui confirmait l’hypothèse.
5. **Décodage :** j’ai converti la chaîne avec un outil de décodage et obtenu le mot de passe en clair.

</details>

## Analyse Blue Team

### <img src="../Images/icones/detection.svg" height="20" alt=""> Détection

- Surveiller les accès à des fichiers JavaScript contenant des données encodées ou obfusquées.
- Analyser les logs d’accès avec des outils de SIEM pour repérer les tentatives d’automatisation ou les utilisateurs inspectant trop souvent le code source.

### <img src="../Images/icones/prevention.svg" height="20" alt=""> Prévention

> [!IMPORTANT]
> Ne jamais inclure de secrets (même encodés) dans du JavaScript côté client.

- Implémenter l’authentification via une API sécurisée côté serveur.
- Limiter l’accès aux ressources critiques à l’aide d’un système de session et de token.

### <img src="../Images/icones/reaction.svg" height="20" alt=""> Réaction

- Revoir les développements contenant du JavaScript sensible.
- Avertir les développeurs et renforcer les revues de code sur la logique d’authentification.
- Obfusquer le code JavaScript uniquement pour retarder l’analyse, mais ne jamais y stocker d’information critique.

---

[← JavaScript - Authentification 2](../Web-Client/Javascript%20-%20Authentification%202.md) · [Sommaire](../README.md) · [JavaScript - Source →](../Web-Client/Javascript%20-%20Source.md)
