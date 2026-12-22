<img src="../Images/bannieres/web-client.svg" alt="Web-Client" width="100%">

# JavaScript - Authentification 2

| Technique | Outil | Parade clé |
| :--- | :--- | :--- |
| Analyse du code JavaScript | Outils de développement | Authentification côté serveur |

## Description du challenge

Ce challenge propose une page web affichant une fenêtre pop-up demandant un identifiant et un mot de passe.

## Principe de la faille

La page demande les identifiants et les vérifie elle-même, sans interroger le serveur. Les valeurs attendues sont donc livrées avec le script, même si elles n’apparaissent pas sous une forme évidente.

## Indice

La pop-up répond tout de suite. À quoi compare-t-elle ce que tu as saisi ?

## Ce que j'ai appris

Changer la présentation d’un secret dans le code ne le protège pas : il suffit de lire le code pour le reconstituer.

## Ma démarche

<details>
<summary><b>⚠ Spoiler : voir ma démarche</b></summary>

<br>

Le nom de la fonction et la façon dont les identifiants sont rangés sont remplacés par `[masqué]`.

1. **Lancement du challenge :** la page demande un identifiant et un mot de passe via des `prompt()`.
2. **Inspection du code source :** j’ai remarqué une balise `<script>` qui appelle une fonction, `[masqué]`, et j’ai ouvert son code dans les outils développeur.
3. **Analyse du JavaScript :** les identifiants sont rangés dans une variable sous la forme `[masqué]`. En suivant ce que le script fait de cette valeur, j’ai pu en extraire le login et le mot de passe.
4. **Vérification :** une alerte (`alert()`) confirme que les identifiants sont bons.

</details>

## Analyse Blue Team

### <img src="../Images/icones/detection.svg" height="20" alt=""> Détection

- Surveiller les accès répétés à cette page.
- Suivre l’exécution des scripts côté client ou l'interaction excessive avec les prompts.
- Détection possible via analyse des logs de navigateur avec une extension de sécurité (ex : CSP violations).

### <img src="../Images/icones/prevention.svg" height="20" alt=""> Prévention

> [!IMPORTANT]
> Ne jamais stocker ni traiter des identifiants côté client.

- Utiliser une authentification côté serveur, avec une base de données sécurisée.
- Mettre en œuvre des pratiques de codage sécurisé : suppression du code sensible dans les pages web, obfuscation, etc.

### <img src="../Images/icones/reaction.svg" height="20" alt=""> Réaction

- Corriger la logique d’authentification pour qu’elle soit traitée côté serveur.
- Mettre en place des revues de sécurité du code avant publication.
- Sensibiliser les développeurs aux failles de logique côté client.

---

[← JavaScript - Authentification](../Web-Client/Javascript%20-%20Authentification.md) · [Sommaire](../README.md) · [JavaScript - Obfuscation →](../Web-Client/Javascript%20-%20Obfuscation.md)
