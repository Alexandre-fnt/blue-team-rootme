<img src="Images/bannieres/accueil.svg" alt="Blue Team × Root-Me" width="100%">

# Blue Team - Root Me Challenges

**[Voir mon profil Root-Me](https://www.root-me.org/Alexandre-fnt?lang=fr)**

Ce projet vise à documenter et analyser différents challenges de la plateforme Root Me que j'ai pu réaliser, en mettant l'accent sur l'approche Blue Team. L'objectif est de comprendre comment les attaques fonctionnent et comment les prévenir et les détecter dans un environnement réel.

## Write-ups

### Cryptanalyse

| Challenge | Technique | Parade clé |
| :--- | :--- | :--- |
| [Encodage ASCII](Cryptanalyse/Encodgae%20ASCII.md) | Décodage d’un message | Contrôle de contenu et DLP |

### Réseau

| Challenge | Technique | Parade clé |
| :--- | :--- | :--- |
| [Authentification Twitter](R%C3%A9seau/Authentification%20twitter.md) | Analyse d’une capture réseau | Imposer HTTPS |
| [FTP - Authentification](R%C3%A9seau/FTP%20-%20authentification.md) | Analyse d’une capture réseau | FTPS ou SFTP |
| [SSL - Échange HTTP](R%C3%A9seau/SSL%20-%20Echange_HTTP.md) | Analyse d’un flux TLS chiffré | Protéger les clés privées, PFS |
| [TELNET - Authentification](R%C3%A9seau/TELNET%20-%20authentification.md) | Analyse d’une capture réseau | SSH |

### Stéganographie

| Challenge | Technique | Parade clé |
| :--- | :--- | :--- |
| [Point à la ligne](St%C3%A9ganographie/Point%20%C3%A0%20la%20ligne.md) | Observation d’une image | Limiter l’accès aux données et les canaux de sortie |

### Web-Client

| Challenge | Technique | Parade clé |
| :--- | :--- | :--- |
| [HTML - Boutons désactivés](Web-Client/HTML%20-%20Boutons%20d%C3%A9sactiv%C3%A9s.md) | Modification de la page dans le navigateur | Vérification côté serveur |
| [JavaScript - Authentification](Web-Client/Javascript%20-%20Authentification.md) | Analyse du code JavaScript | Authentification côté serveur |
| [JavaScript - Authentification 2](Web-Client/Javascript%20-%20Authentification%202.md) | Analyse du code JavaScript | Authentification côté serveur |
| [JavaScript - Obfuscation](Web-Client/Javascript%20-%20Obfuscation.md) | Décodage d’une chaîne obfusquée | Aucun secret côté client |
| [JavaScript - Source](Web-Client/Javascript%20-%20Source.md) | Analyse du code JavaScript | Authentification côté serveur |

### Web-Serveur

| Challenge | Technique | Parade clé |
| :--- | :--- | :--- |
| [HTML - Code source](Web-Serveur/HTML-Code_source.md) | Lecture du code source | Aucune donnée sensible dans le HTML |
| [HTTP - Directory indexing](Web-Serveur/HTTP-Directory%20indexing.md) | Exploration d’un index de répertoire | Désactiver l’indexation |
| [HTTP - Filtrage IP](Web-Serveur/HTTP-Filtrage_IP.md) | Contournement d’un filtrage par IP | Vérifier l’adresse source réelle |
| [HTTP - User-Agent](Web-Serveur/HTTP-User_agents.md) | Usurpation du User-Agent | Authentification robuste |
| [PHP - Injection de commande](Web-Serveur/PHP-Injection_de_commande.md) | À compléter | À compléter |

## Structure d'un write-up

| Section | Contenu |
| :--- | :--- |
| **Description du challenge** | Brève explication de l'objectif du challenge |
| **Principe de la faille** | Comment fonctionne la vulnérabilité, sans la solution |
| **Indice** | Une piste pour chercher par soi-même |
| **Ce que j'ai appris** | Ce que je retiens du challenge |
| **Ma démarche** | Mon raisonnement, dans un bloc spoiler, avec les réponses remplacées par `[masqué]` |
| <img src="Images/icones/detection.svg" height="16" alt=""> **Détection** | Comment détecter cette attaque dans un environnement de production |
| <img src="Images/icones/prevention.svg" height="16" alt=""> **Prévention** | Les bonnes pratiques et contre-mesures pour empêcher cette attaque |
| <img src="Images/icones/reaction.svg" height="16" alt=""> **Réaction** | Comment réagir efficacement si une attaque de ce type est détectée |

<details>
<summary>Modèle à copier pour un nouveau write-up</summary>

```markdown
<img src="../Images/bannieres/web-client.svg" alt="Web-Client" width="100%">

# Nom du challenge

| Technique | Outil | Parade clé |
| :--- | :--- | :--- |
| ... | ... | ... |

## Description du challenge

...

## Principe de la faille

...

## Indice

...

## Ce que j'ai appris

...

## Ma démarche

<details>
<summary><b>⚠ Spoiler : voir ma démarche</b></summary>

<br>

Les réponses sont remplacées par `[masqué]`.

1. **Étape :** ...

</details>

## Analyse Blue Team

### <img src="../Images/icones/detection.svg" height="20" alt=""> Détection

- ...

### <img src="../Images/icones/prevention.svg" height="20" alt=""> Prévention

> [!IMPORTANT]
> La mesure la plus importante.

- ...

### <img src="../Images/icones/reaction.svg" height="20" alt=""> Réaction

- ...

---

[Sommaire](../README.md)
```

Bannières disponibles : `cryptanalyse`, `reseau`, `steganographie`, `web-client`, `web-serveur`.

</details>

## Images et illustrations

Les fichiers `.md` incluent des captures d'écran ou des images pour mieux illustrer les attaques et leur impact. Ces images sont stockées dans le dossier `Images/` et sont parfois floutées pour éviter de divulguer directement les solutions.

## À propos

Les informations contenues dans ce dépôt ne sont pas garanties comme étant 100 % exactes. Des erreurs peuvent s'être glissées dans les explications ou les analyses. Si tu remarques une erreur ou une imprécision, n'hésite pas à me contacter par mail : ecajalexandre@gmail.com.