<img src="../Images/bannieres/cryptanalyse.svg" alt="Cryptanalyse" width="100%">

# Encodage ASCII

| Difficulté estimée | Technique | Outil | Parade clé |
| :--- | :--- | :--- | :--- |
| Facile | Décodage ASCII hexadécimal | dCode | Contrôle de contenu et DLP |

## Description du challenge

Ce challenge consiste à décoder un message chiffré en ASCII hexadécimal afin d'obtenir le flag.

## Méthode d'attaque

1. **Analyse de l’énoncé :** il indique que le message est encodé en ASCII hexadécimal.
2. **Utilisation d’un outil en ligne :**

   - Rendez-vous sur le site [https://www.dcode.fr/code-ascii](https://www.dcode.fr/code-ascii).
   - Collez la chaîne de caractères fournie.
   - Sélectionnez le décodage *ASCII Hexadecimal → Texte*.

## Analyse Blue Team

### <img src="../Images/icones/detection.svg" height="20" alt=""> Détection

- Surveiller les transferts de fichiers ou de messages contenant des chaînes hexadécimales suspectes.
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
