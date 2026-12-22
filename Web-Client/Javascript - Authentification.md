<img src="../Images/bannieres/web-client.svg" alt="Web-Client" width="100%">

# JavaScript - Authentification

| Technique | Outil | Parade clé |
| :--- | :--- | :--- |
| Analyse du code JavaScript | Outils de développement | Authentification côté serveur |

## Description du challenge

Ce challenge présente une page d'authentification classique avec un formulaire HTML. L'objectif est de retrouver le login et le mot de passe permettant de s'authentifier, mais aucune information n'est directement visible.

## Principe de la faille

La vérification des identifiants est faite par du JavaScript, dans le navigateur. Pour pouvoir comparer, ce code doit contenir la bonne réponse, et tous les visiteurs le reçoivent.

## Indice

Que se passe-t-il exactement quand tu cliques sur le bouton ?

## Ce que j'ai appris

Une authentification ne vaut rien si c’est le navigateur du visiteur qui la vérifie.

## Ma démarche

<details>
<summary><b>⚠ Spoiler : voir ma démarche</b></summary>

<br>

Le nom de la fonction et la commande utilisée sont remplacés par `[masqué]`.

1. **Inspection du code HTML :** j’ai ouvert l’outil développeur du navigateur (`F12`) pour regarder comment le formulaire était construit.
2. **Suivi du bouton :** j’ai remarqué que le bouton d’authentification appelait une fonction JavaScript, `[masqué]`.
3. **Lecture de la fonction :** dans l’onglet **Console**, j’ai affiché son contenu avec la commande `[masqué]`. Les identifiants y étaient écrits en clair.

</details>

## Analyse Blue Team

### <img src="../Images/icones/detection.svg" height="20" alt=""> Détection

- Sur un site réel, cette attaque ne laisserait que très peu de traces côté serveur.
- Une solution de monitoring front-end ou un WAF avancé pourrait détecter des comportements suspects liés à la console du navigateur.
- Des outils comme Content Security Policy (CSP) reporting peuvent détecter des tentatives d’exécution JavaScript non autorisées.

### <img src="../Images/icones/prevention.svg" height="20" alt=""> Prévention

> [!IMPORTANT]
> Ne jamais hardcoder de secrets dans le code JavaScript côté client.

- Utiliser une vraie logique d’authentification côté serveur.
- Minimiser et ofusquer le code JavaScript pour compliquer l’analyse (ce n’est pas une solution complète mais peut ralentir l'attaquant).
- Ajouter une Content Security Policy (CSP) stricte pour limiter l’exécution de code malicieux.
- Désactiver l'accès à la console JS pour les utilisateurs non autorisés via des scripts de contrôle.

### <img src="../Images/icones/reaction.svg" height="20" alt=""> Réaction

- Si une fuite de credentials est suspectée, changer immédiatement les identifiants.
- Implémenter une authentification sécurisée côté serveur.
- Auditer le code source pour s'assurer qu'aucune autre fonction ou variable ne contient des données sensibles côté client.
- Communiquer avec les développeurs pour former à la sécurité des scripts frontend.

---

[← HTML - Boutons désactivés](../Web-Client/HTML%20-%20Boutons%20d%C3%A9sactiv%C3%A9s.md) · [Sommaire](../README.md) · [JavaScript - Authentification 2 →](../Web-Client/Javascript%20-%20Authentification%202.md)
