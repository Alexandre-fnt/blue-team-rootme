<img src="../Images/bannieres/reseau.svg" alt="Réseau" width="100%">

# Authentification Twitter

| Technique | Outil | Parade clé |
| :--- | :--- | :--- |
| Analyse d’une capture réseau | Wireshark | Imposer HTTPS |

## Description du challenge

Ce challenge repose sur l’analyse d’une capture réseau contenant une session d’authentification à un service simulant Twitter. L’objectif est de retrouver le mot de passe de l’utilisateur.

## Principe de la faille

Quand une connexion n’est pas chiffrée, toute personne qui observe le réseau peut lire les identifiants envoyés. Les encoder avant l’envoi n’y change rien.

## Indice

Une valeur qui a l’air illisible n’est pas forcément chiffrée.

## Ce que j'ai appris

Un mot de passe encodé mais envoyé sans chiffrement est un mot de passe envoyé en clair.

## Ma démarche

<details>
<summary><b>⚠ Spoiler : voir ma démarche</b></summary>

<br>

L’en-tête, le mécanisme d’authentification et l’encodage sont remplacés par `[masqué]`.

1. **Analyse de la capture :** j’ai ouvert la capture avec Wireshark. Une seule trame est présente, ce qui simplifie l’analyse.
2. **Inspection du protocole HTTP :** dans la section **Hypertext Transfer Protocol (HTTP)** de la trame, un en-tête a attiré mon attention : `[masqué]`.
3. **Identification du mécanisme :** cet en-tête correspond à `[masqué]`, qui encode simplement les identifiants, sans les chiffrer.
4. **Extraction du mot de passe :** j’ai copié la valeur et je l’ai décodée. Le mot de passe est ainsi récupéré en clair.

</details>

## Analyse Blue Team

### <img src="../Images/icones/detection.svg" height="20" alt=""> Détection

- Analyse des logs HTTP pour identifier les authentifications envoyées sans chiffrement
- Détection de trafic HTTP non chiffré contenant des credentials
- Utilisation d’IDS/IPS (ex : Snort, Suricata) pour repérer les authentifications en clair

### <img src="../Images/icones/prevention.svg" height="20" alt=""> Prévention

> [!IMPORTANT]
> Ne jamais transmettre d’identifiants en HTTP sans chiffrement

- Utiliser HTTPS pour chiffrer les échanges (TLS)
- Implémenter des méthodes d’authentification sécurisées (tokens, OAuth, sessions sécurisées)
- Désactiver les mécanismes d’authentification obsolètes

### <img src="../Images/icones/reaction.svg" height="20" alt=""> Réaction

- Identifier les comptes compromis et forcer la réinitialisation des mots de passe
- Informer les utilisateurs du risque de fuite d’identifiants
- Mettre en place une supervision accrue du trafic réseau
- Corriger rapidement la configuration pour imposer HTTPS

---

[← Encodage ASCII](../Cryptanalyse/Encodgae%20ASCII.md) · [Sommaire](../README.md) · [FTP - Authentification →](../R%C3%A9seau/FTP%20-%20authentification.md)
