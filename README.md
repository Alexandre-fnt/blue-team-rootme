<img src="Images/bannieres/accueil.svg" alt="Blue Team × Root-Me" width="100%">

# Blue Team - Root Me Challenges

Ce projet vise à documenter et analyser différents challenges de la plateforme Root Me que j'ai pu réaliser, en mettant l'accent sur l'approche Blue Team. L'objectif est de comprendre comment les attaques fonctionnent et comment les prévenir et les détecter dans un environnement réel.

## Write-ups

### Cryptanalyse

| Challenge | Technique | Parade clé |
| :--- | :--- | :--- |
| [Encodage ASCII](Cryptanalyse/Encodgae%20ASCII.md) | Décodage ASCII hexadécimal | Contrôle de contenu et DLP |

### Réseau

| Challenge | Technique | Parade clé |
| :--- | :--- | :--- |
| [Authentification Twitter](R%C3%A9seau/Authentification%20twitter.md) | Identifiants HTTP Basic en Base64 | Imposer HTTPS |
| [FTP - Authentification](R%C3%A9seau/FTP%20-%20authentification.md) | Identifiants FTP en clair | FTPS ou SFTP |
| [SSL - Échange HTTP](R%C3%A9seau/SSL%20-%20Echange_HTTP.md) | Déchiffrement TLS avec une clé privée exposée | Protéger les clés privées, PFS |
| [TELNET - Authentification](R%C3%A9seau/TELNET%20-%20authentification.md) | Identifiants Telnet en clair | SSH |

### Web-Client

| Challenge | Technique | Parade clé |
| :--- | :--- | :--- |
| [HTML - Boutons désactivés](Web-Client/HTML%20-%20Boutons%20d%C3%A9sactiv%C3%A9s.md) | Suppression de l’attribut `disabled` | Vérification côté serveur |
| [JavaScript - Authentification](Web-Client/Javascript%20-%20Authentification.md) | Identifiants en clair dans une fonction | Authentification côté serveur |
| [JavaScript - Authentification 2](Web-Client/Javascript%20-%20Authentification%202.md) | Identifiants stockés dans une liste | Authentification côté serveur |
| [JavaScript - Obfuscation](Web-Client/Javascript%20-%20Obfuscation.md) | Mot de passe encodé en URL encoding | Aucun secret côté client |
| [JavaScript - Source](Web-Client/Javascript%20-%20Source.md) | Mot de passe en clair dans le script | Authentification côté serveur |

### Web-Serveur

| Challenge | Technique | Parade clé |
| :--- | :--- | :--- |
| [HTML - Code source](Web-Serveur/HTML-Code_source.md) | Mot de passe laissé dans le HTML | Aucune donnée sensible dans le HTML |
| [HTTP - Directory indexing](Web-Serveur/HTTP-Directory%20indexing.md) | Exploration d’un index de répertoire | Désactiver l’indexation |
| [HTTP - Filtrage IP](Web-Serveur/HTTP-Filtrage_IP.md) | Usurpation d’IP par en-tête HTTP | Ignorer les en-têtes fournis par le client |
| [HTTP - User-Agent](Web-Serveur/HTTP-User_agents.md) | Usurpation du User-Agent | Authentification robuste |
| [PHP - Injection de commande](Web-Serveur/PHP-Injection_de_commande.md) | À compléter | À compléter |

## Structure d'un write-up

| Section | Contenu |
| :--- | :--- |
| **Description du challenge** | Brève explication de l'objectif du challenge |
| **Méthode d'attaque** | Explication détaillée de la méthode utilisée pour réussir le challenge |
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

## Méthode d'attaque

1. **Étape** : ...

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

Bannières disponibles : `cryptanalyse`, `reseau`, `web-client`, `web-serveur`.

</details>

## Images et illustrations

Les fichiers `.md` incluent des captures d'écran ou des images pour mieux illustrer les attaques et leur impact. Ces images sont stockées dans le dossier `Images/` et sont parfois floutées pour éviter de divulguer directement les solutions.

## À propos

Les informations contenues dans ce dépôt ne sont pas garanties comme étant 100 % exactes. Des erreurs peuvent s'être glissées dans les explications ou les analyses. Si tu remarques une erreur ou une imprécision, n'hésite pas à me contacter par mail : ecajalexandre@gmail.com.