<img src="../Images/bannieres/cryptanalyse.svg" alt="Cryptanalyse" width="100%">

# Encodage ASCII

| Difficulté estimée | Technique | Outil | Parade clé |
| :--- | :--- | :--- | :--- |
| Facile | Décodage d’un message | Outil de décodage en ligne | Contrôle de contenu et DLP |

## Description du challenge

Ce challenge consiste à décoder un message encodé en ASCII afin d'obtenir le flag.

## Principe de la faille

Un encodage est une convention publique qui sert à représenter des données, pas à les protéger. Toute personne qui reconnaît le format peut retrouver le message d’origine, sans clé.

## Indice

Regarde quels caractères composent le message, et surtout lesquels n’y sont jamais.

## Ce que j'ai appris

Reconnaître un format d’encodage est déjà la moitié du travail.

## Ma démarche

<details>
<summary><b>⚠ Spoiler : voir ma démarche</b></summary>

<br>

Le format exact est remplacé par `[masqué]`.

1. **Analyse de l’énoncé :** il indique comment le message est encodé : `[masqué]`.
2. **Décodage :** j’ai collé la chaîne dans un outil de décodage en ligne et choisi le format correspondant.
3. **Résultat :** le texte obtenu contient le flag.

</details>

## Analyse Blue Team

### <img src="../Images/icones/detection.svg" height="20" alt=""> Détection

- Surveiller les transferts de fichiers ou de messages contenant des chaînes encodées suspectes.
- Détecter les tentatives d’obfuscation de données via des formats encodés (hex, base64, ASCII...).

### <img src="../Images/icones/prevention.svg" height="20" alt=""> Prévention

> [!IMPORTANT]
> Utiliser des outils DLP (Data Loss Prevention) capables de reconnaître et bloquer des encodages de données sensibles.

- Mettre en place des contrôles de contenu pour identifier les encodages anormaux dans les flux réseau ou les e-mails.

### <img src="../Images/icones/reaction.svg" height="20" alt=""> Réaction

- Déterminer l’origine du message encodé et vérifier s’il contient des données sensibles.
- Former les analystes SOC à reconnaître les schémas d’encodage classiques (Base64, ASCII, Hex...).

---

[Sommaire](../README.md) · [Authentification Twitter →](../R%C3%A9seau/Authentification%20twitter.md)
