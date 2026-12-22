<img src="../Images/bannieres/reseau.svg" alt="Réseau" width="100%">

# SSL - Échange HTTP

| Technique | Outil | Parade clé |
| :--- | :--- | :--- |
| Analyse d’un flux TLS chiffré | Wireshark | Protéger les clés privées, PFS |

## Description du challenge

Ce challenge consiste à analyser une capture réseau d’un échange HTTP chiffré via SSL/TLS. L’objectif est de récupérer les informations échangées.

## Principe de la faille

Le chiffrement TLS dépend du secret de la clé privée du serveur. Si cette clé fuite et que la connexion n’utilise pas la confidentialité persistante (PFS), un trafic capturé peut être déchiffré, même longtemps après.

## Indice

Le chiffrement n’est pas cassé. Que faudrait-il avoir pour lire cet échange normalement ? Relis bien l’énoncé.

## Ce que j'ai appris

Un chiffrement solide ne sert à rien si la clé est accessible.

## Ma démarche

<details>
<summary><b>⚠ Spoiler : voir ma démarche</b></summary>

<br>

L’endroit où se trouve la clé et les données récupérées sont remplacés par `[masqué]`.

1. **Ouverture de la capture dans Wireshark :** on observe du trafic SSL/TLS.
2. **Constat :** les échanges HTTP sont chiffrés, donc invisibles par défaut.
3. **Indice dans l’énoncé :** il m’a mené à `[masqué]`, où se trouvait la clé privée utilisée lors de l’échange.
4. **Import de la clé dans Wireshark :** j’ai ajouté la clé dans les préférences du protocole TLS.
5. **Lecture du flux déchiffré :** les échanges sont devenus lisibles. En suivant le flux, j’ai retrouvé `[masqué]`, qui permet de valider le challenge.

</details>

## Analyse Blue Team

### <img src="../Images/icones/detection.svg" height="20" alt=""> Détection

- Analyse réseau montrant un trafic TLS pouvant indiquer une compromission si la clé privée fuite.
- Surveillance des téléchargements ou accès à des fichiers contenant des clés privées.

### <img src="../Images/icones/prevention.svg" height="20" alt=""> Prévention

> [!IMPORTANT]
> Ne jamais exposer une clé privée sur un site ou un dépôt public.

- Utiliser des certificats éphémères ou avec PFS (Perfect Forward Secrecy) pour éviter le déchiffrement même en cas de fuite de la clé.
- Restreindre l’accès aux certificats/clefs sur les serveurs via des permissions strictes.

### <img src="../Images/icones/reaction.svg" height="20" alt=""> Réaction

- Révoquer et régénérer les certificats compromis immédiatement.
- Rechercher les fuites de données liées à la compromission du canal SSL.
- Mettre en place une surveillance continue des fichiers sensibles et des accès aux certificats.

---

[← FTP - Authentification](../R%C3%A9seau/FTP%20-%20authentification.md) · [Sommaire](../README.md) · [TELNET - Authentification →](../R%C3%A9seau/TELNET%20-%20authentification.md)
